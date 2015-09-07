# Motivation

Non-coding single nucleotide polymorphisms (ncSNPs) play an important role in chromatin structure and variation, and more generally can have an impact on gene regulation. Specifically, unlike coding SNPs that can alter amino acids, ncSNPs can directly affect the transcription of neighboring genes. Their mechanisms to do so include altering transcription binding affinity, promoter methylation, and the functions of other regulatory elements. Furthermore, ncSNPs have been shown to regulate chromatin structure in a sequence-dependent fashion. Being able to distinguish functional ncSNPs from those that are benign has important implications in identifying and treating disease.

# Problem Setup

We look to incorporate various types of intra-genomic features into a single framework, to classify ncSNPs as functional or benign (i.e. multi-modal learning). Furthermore, we hope to bypass manual feature construction by utilizing deep learning, such that we can learn novel representations from raw genomic data. 

### Datasets:

Given that our task is binary classification (functional ncSNP or not), we constructed a positive and negative set. 
Our positive set consisted of ncSNPs from the GWAS (Genome Wide Association Studies) catalog. 


