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
# Sequence Alignment and Paralog Filtering
Now that we have extracted the sequences out of our assemblies captus will put them together in matrices and perform clipping and filtering. Captus saves intermediate steps allowing us to access intermediate matrices. For example, we can access a locus alignment before paralogs are filtered out, so the we can use an alternative method for paralog detection.

Run the aligment:
```bash
captus align -e 03_extractions
```
## Congratulations we have sequences for downstream analysis
Next step is [[Phylogenetic Analysis]]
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
