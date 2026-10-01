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
# Cleaning the raw reads
Within home directory, create a folder captus_work then set this folder as current directory
```bash
mkdir captus_work
cd captus_work
```
Create folder 00_raw and put the raw reads (FASTQ files) into this folder.
```bash
mkdir 00_raw
``` 
then run captus clean
```bash
captus clean -r 00_raw
```
Using the command above (without specifying the output folder), captus will produce the clean reads automatically in folder 01_cllean_reads.
# De Novo Assembly
Run the following command to perform de novo assembly for all the samples with default settings optimized for targeted-capture and genome skimming data.
```bash
captus assemble -r 01_clean_reads
```
Using the command above (without specifying the output folder), captus will produce the assemblies automatically in folder 02_assemblies.
# Extract Target Sequences
A reference target file in fasta format is needed before extracting the target. In this study, the target file is baitset_clean_fixed.fasta. The file contain multiple references specified for a baitset. Formatting is important so captus can interpret the file correctly. 

When multiple reference sequences per locus are found in the reference dataset, CAPTUS will evaluate during the extraction which of those references matches your assembly best based on similarity and total recovered length percentage.

```bash
captus extract \
  -a 02_assemblies \
  -n baitset_clean_fixed.fasta \
  --threads 8
```
# Fourth Step: Sequence Alignment and Paralog Filtering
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
