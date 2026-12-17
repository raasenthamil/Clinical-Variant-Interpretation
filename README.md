# Clinical SNV Analysis using Galaxy

## Overview
SNV (Single Nucleotide Variant) analysis pipeline built in Galaxy for clinical variant interpretation. Raw sequencing data was processed through QC, mapping, variant calling, filtering and annotation to identify clinically relevant variants.

## Tools Used
- FastQC, MultiQC
- Samtools Flagstat
- BWA-MEM, Samtools
- FreeBayes
- SnpEff eff
  
##Link
https://usegalaxy.eu/published/workflow?id=2e528d2c4bccf7b5

## Workflow

### 1. QC Check
- Uploaded raw FASTQ files to Galaxy
- Ran **FastQC** to check read quality, GC content, adapter contamination and duplication
- Checked per-base sequence quality and read length
- Used **MultiQC** to combine and summarize all FastQC reports

### 2. Mapping / Alignment
- Aligned cleaned reads to human reference genome **GRCh38/hg38** using **BWA-MEM**
- Converted SAM to sorted BAM using **Samtools**
- Ran **Samtools Flagstat** to check mapping rate, properly paired reads, duplicates and total reads
- Indexed BAM file for downstream analysis

### 3. Variant Calling
- Called variants from sorted BAM file using **FreeBayes**
- Generated raw VCF file containing SNVs and Indels
- Checked total variant count, QUAL score and depth (DP)

### 4. Filtering
- Filtered variants based on:
    - Quality: QUAL > 20, DP > 10
    - Population frequency: gnomAD AF < 0.01 (1%)
    - Functional region: Exonic / Splice-site variants prioritized
- Removed common and low-quality variants

### 5. Annotation
- Annotated filtered VCF using **SnpEff eff**
- Added information:
    - Gene, Transcript, HGVS (c. / p.)
    - Consequence: Missense / Nonsense / Frameshift / Splice-site
    - Population frequency: gnomAD
    - Clinical significance: ClinVar
    - In-silico predictors: SIFT, PolyPhen-2, CADD

### 6. Interpretation
- Classified final variants using **ACMG Guidelines**
- Categories: Pathogenic / Likely Pathogenic / VUS / Likely Benign / Benign
- Verified using ClinVar, gnomAD, OMIM and literature
- Prepared clinical report with HGVS, classification and interpretation

## Output
- Filtered & Annotated VCF
- Final candidate variant list
- ACMG classification & Clinical Report

## License
MIT License
