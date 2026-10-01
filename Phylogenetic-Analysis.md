# Input preparation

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
