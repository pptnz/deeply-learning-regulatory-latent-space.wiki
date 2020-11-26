For making bins around TSS, we used the command below. We divided 4000 bp (TSS ±2000 bp) into 40 windows.
```
bedtools makewindows -b tss_valid_chr.txt -n 40 -i src > tss_valid_chr_100bp.bed
```

We followed the method of [AttentiveChrome](https://github.com/QData/AttentiveChrome) for downloading and preprocessing histone modification data.

### Download
```
cell_lines=("E003" "E004" "E005" "E006" "E007" "E011" "E016" "E038" "E047" "E066" "E087" "E114" "E116" "E117" "E118" "E119" "E120" "E123")
histone_marks=("H3K4me3" "H3K4me1" "H3K36me3" "H3K9me3" "H3K27me3" "H3K27ac" "H3K9ac")
for cell_line in "${cell_lines[@]}"
do
    for histone_mark in "${histone_marks[@]}"
    do
         wget -b "https://egg2.wustl.edu/roadmap/data/byFileType/alignments/consolidated/${cell_line}-${histone_mark}.tagAlign.gz"
    done
done
```

### Preprocess
```
gunzip E123-H3K27me3.tagAlign.gz
bedtools bedtobam -i E123-H3K27me3.tagAlign -g hg19chrom.sizes > E123-H3K27me3.bam 
samtools sort E123-H3K27me3.bam -o sorted_E123-H3K27me3.bam 
samtools index sorted_E123-H3K27me3.bam 
bedtools multicov -bams sorted_E123-H3K27me3.bam -bed tss_valid_chr_100bp.bed > covered_E123-H3K27me3.bed 
```