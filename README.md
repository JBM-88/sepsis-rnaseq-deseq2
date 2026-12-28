# sepsis-rnaseq-deseq2
Whole-Blood Transcriptomic Analysis of Sepsis Severity (GSE185263)

Multivariable differential gene expression analysis in R (DESeq2) investigating whole-blood transcriptional signatures associated with 24-hour organ dysfunction (Sequential Organ Failure Assessment, SOFA) in emergency room (ER) patients with suspected sepsis.

Research Question:

Which genes differ in whole blood at ER presentation between patients with high (SOFA >= 5, n = 32) and low (SOFA < 2, n = 125) 24-hour SOFA scores after adjusting for recruitment site, sex, and age?

Dataset & Cohort:

• Source: NCBI GEO accession GSE185263 (Baghela & Hancock, EBioMedicine 2022)
• Sample Selection: Filtered 392 total samples to 266 Emergency Room patients, then compared extreme severity groups (157 patients across Australia, Colombia, Netherlands, and Vancouver) before incorporating all 266 ER patients in a continuous SOFA sensitivity model.
• Gene Filtering: Retained 14,257 genes with >= 10 counts in at least 32 samples (size of the smaller group).

Methods & Sensitivity Analyses:

1. Primary Multivariable Model (DESeq2): Modeled raw counts using ~ site + sex + age + group (B_High vs. A_Low) with Benjamini–Hochberg FDR control (alpha = 0.05).
2. Site-Confounding Check: Compared discovery overlap with and without site adjustment (~ sex + age + group).
3. Leave-One-Site-Out Sensitivity Analysis: Re-estimated the full multivariable model excluding each recruitment site sequentially to test directional stability of top hits.
4. Continuous Severity Model: Evaluated gene expression per 1-point SOFA increase across all 266 ER patients (~ site + sex + age + sofa).

Key Findings:

• 263 Differentially Expressed Genes (5% BH-FDR): 157 upregulated and 106 downregulated in high-SOFA patients.
• Top Dysregulated Markers:
	• TNIP3 (NF-κB inflammatory feedback regulator): 4.04× higher expression in high-SOFA patients.
	• TFRC (transferrin receptor): 2.30× higher expression in high-SOFA patients.
	• LINC01011: ~41% lower expression in high-SOFA patients.
• Cross-Cohort Robustness: Directional upregulation of TNIP3 and TFRC persisted across all four leave-one-site-out subsets and in the continuous 266-patient SOFA model.

Repository Contents:

• sepsis_sofaseverity_deseq2.Rmd — Complete R Markdown workflow (exploratory plots, DESeq2 models, EnhancedVolcano visualization, and sensitivity analyses).
• sepsis_sofaseverity_deseq2.pdf — Knitted report containing all figures, tables, and sessionInfo().

How to Reproduce:

1. Download GSE185263_clinical_metadata.csv and GSE185263_gene_counts.csv from NCBI GEO (GSE185263) into the same directory as the .Rmd file.
2. Install required R/Bioconductor packages: DESeq2, EnhancedVolcano, and tidyverse.
3. Knit sepsis_sofaseverity_deseq2.Rmd in RStudio.
