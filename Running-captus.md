# Activation
To activate captus
```bash
conda activate captus
```

# Input Preparation

Generally, renaming samples is to think on how we want the names in the final phylogenetic tree. But if names are too long or subject to change, we can use codes that later can be replaced by names, but this requires some programming skills.

Special characters that are safe to use in the sample name are dash (-) and underscore (_) (underscore is commonly used to replace spaces in many phylogenetic programs).

Do not use spaces or other special characters (e.g. ! " # $ % & ( ) * + , . / : ; < = > ? @ ] [ \ ^ { | } ~). 

Also, do not use double underscore (__) as captus uses them internally.

The format that is used in this pipeline:
```bash
Genus_speciesDNA#_R1.fastq.gz
Genus_speciesDNA#_R2.fastq.gz
```
# Cleaning the Reads
The data in usage today comes from a [published phylogeny in the Lecythidaceae](https://doi.org/10.3100/hpib.v29iss1.2024.n18) that employed both target sequencing of custom markers and genome skimming, the latter aiming to obtain chloroplast data. The data has been subsampled so it can be run in personal computers.

Let’s start the analysis with cleaning the raw reads using the clean command. The clean command trims adapter sequences and low-quality bases, and filters out reads with low average quality score.

Navigate inside your terminal to within the captus_workshop folder, then:

captus clean -r 00_raw
Let's look at the output in the folder 01_clean_reads. Pay special attention to the HTML reports 01_qc_stats_before and 02_qc_stats_after

Second Step: De Novo Assembly
Run the following command to perform de novo assembly for all the samples with default settings optimized for targeted-capture and genome skimming data.

captus assemble -r 01_clean_reads
Let's look at the output in the newly created folder 02_assemblies



Third Step: Extract Target Sequences
A reference target file in fasta format is needed before we can do the extraction of our target. The file can contain multiple references for a single region, for example samples from multiples species from the same locus. Formatting is important so CAPTUS can interpret the file correctly. CAPTUS can interpret DNA and aminoacid sequences.

When multiple reference sequences per locus are found in the reference dataset, CAPTUS will evaluate during the extraction which of those references matches your assembly best based on similarity and total recovered length percentage.

Here is an example of a reference protein dataset that has two loci (called accD and cemA) with five reference sequences each (probably coming from different taxa to expand phylogenetic coverage).

>AA-S46062.1-accD [cluster_size=80]
MALQSLRGSMRSVVGKRICPLIEYAIFPPLPRIIVYASRRARMQRGNYSLIKKPKKVSTLRQYQSTKSPMYQSLQRICGVREWLNKYCMWKEVDEKDFG*
>AAZ94660.1-accD [cluster_size=17]
MEKRWLNSMLSKGELEYRCRLSKSINSLGPIESEGSIINNMNKNIPSHSDSYNSSYSTVDDLVGIRNFVSYDTFLVRDSNSSSYSIYLDIENQIFEIDN*
>ABH88096.1-accD [cluster_size=3]
MQKWRFNSMLLNRELEYGCEFKESLGPIENTSLNEEPKILSDIHKKINRWDDSDNSSYNSLDYLVGADNIQDFLSDKTFLVRDNKRNSYSIYLDIEKKT*
>ABW20568.1-accD [cluster_size=7]
MQNWINNSFQAEFEQESYFGSLGENSMNPRSGGDRYPEALIIRDITGETSAIYFDITDQILENDTHQTILASPIENDLWAEKDISIDIYRYINELIFYD*
>ACU46588.1-accD [cluster_size=1]
MAKYWFNLMLSYKMLSYNKLEHRCGLSKSMDNLNDLGHIGGNEELILNENDAKKNILGLENYNTHSINYLFDSRNIYNLIYNETFLVRNSNGYHYFVYF*
>QNK04966.1-cemA [cluster_size=1]
MKNKKAFIPLLHITFIVFLPWWIAFLFNKGLESWVINWWNTSKSEIFLNDIQEKNILEKFIELEELLLLDEMIKEYPET*
>QNP0849-5.1-cemA [cluster_size=4]
MTKKKAFTPIFYLSFLLFLPWWIDLLFNKCLRSWPTHWWNTRQSEMFLTTLQEKSLLEKFLELEEFLFLDKIIKKEFET*
>QNP08626.1-cemA [cluster_size=2]
MIKNKVFTPLFYLAFIVFLPWGIYFLLNKCMGSWTTNWWTTRESEILSTNINENSLLEKFIQFEEFLLLDEIIKKDTET*
>QNQ64689.1-cemA [cluster_size=9]
MAKNKICIPFISIVFLPWWISFLFKKDFESWVTNWWNTSKSEILLNDIQEKSILKTFIELEELFLLDEMLKEYPETRLQ*
>QPZ48083.1-cemA [cluster_size=7]
MAKKKAFISLIYLASIVFLPWWLSFTFNKSMESWVKNCWNTGPSENFLNDIEEKIIIKKFIELEELSLFDEILKDYTQD*
Here is an explanation of the formatting:



The sequence name (any text found before the first space) can contain multiple - characters, but only the last one will become the separator.
Any text found before the separator will be considered as sequence ID.
Any text found after the the separator will become the locus name.
Any text found after the first space is considered the description and this text is optional.
If for any reason the assembly step did not work [download the assemblies from this link](https://www.dropbox.com/scl/fi/brwtk22kg91vtii9ir0p4/02_assemblies.zip?rlkey=lwfdb5jvjpfun9mmqckuheesw&dl=0)

captus extract \
    -a 02_assemblies \
    --nuc_refs targets/Lecy_NUC_CDS354.FNA \
    --ptd_refs SeedPlantsPTD \
    --mit_refs SeedPlantsMIT \
    --dna_refs targets/Lecy_nrDNA_PTD_DNA40.fasta \
    --cluster_leftovers \
    --cl_min_identity 81 \
    --cl_tmp_dir .
Let's look at the results



the FASTA files (*.faa and *.fna; highlighted in the image above) in each directory store the extracted sequences

Fourth Step: Sequence Alignment and Paralog Filtering
Now that we have extracted the sequences out of our assemblies CAPTUS will put them together in matrices and perform clipping and filtering. A great quality of CAPTUS is that it saves intermediate steps allowing the user to acces intermediate matrices. For example, the user can access a locus aligment beefore paralogs are filtered out, so the user can use an alternative method for paralog detection.

Let's run the aligment:

captus align -e 03_extractions
Let's look at the results



[A full explanation of the output can be found here](https://edgardomortiz.github.io/captus.docs/assembly/align/output/)

Let's look at the matrices that still contain paralogs. Since we provided our own targets we need to navigate to:

04_alignments/03_trimmed/04_unfiltered/04_misc_DNA/02_matches_flanked
These aligments along with captus-align_astral-pro.tsv can be used as inputs with ASTRAL-pro.

Now, let's look at the aligments that paralogs filtered out, ready for phylogenetic analysis:

04_alignments/03_trimmed/06_informed/04_misc_DNA/02_matches_flanked
Captus also produces a nice report: captus-align_report.html

Fifth: Phylogenetic inference:
While most likely you might need to do some more processing to your alignents, we can inferred a concatenated phylogeny using IQ-TREE:

mkdir 05_phylogeny && cd 05_phylogeny
iqtree3 -p ../04_alignments/03_trimmed/06_informed/01_coding_NUC/02_NT -pre concat -T AUTO
-p : NEXUS/RAxML partition file or path to a directory with alignments -pre : Prefix for output files -T : Number of cores/threads to use or AUTO-detect (default: 1)

Results can be opened in FIGTREE

Congratulations you have completed the tutorial


for file in 04_alignments/03_trimmed/06_informed/01_coding_NUC/03_genes_trimAL/*.fna
do
    base=$(basename "$file" .fna)

    iqtree \
        -s "$file" \
        -m MFP \
        -bb 1000 \
        -nt 4 \
        -pre "04_alignments/03_trimmed/06_informed/01_coding_NUC/iqtree_gene_output/$base"
done
