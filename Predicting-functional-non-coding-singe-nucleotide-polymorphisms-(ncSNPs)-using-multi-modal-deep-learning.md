# Motivation

Non-coding single nucleotide polymorphisms (ncSNPs) play an important role in chromatin structure and variation, and more generally can have an impact on gene regulation. Specifically, unlike coding SNPs that can alter amino acids, ncSNPs can directly affect the transcription of neighboring genes. Their mechanisms to do so include altering transcription binding affinity, promoter methylation, and the functions of other regulatory elements. Furthermore, ncSNPs have been shown to regulate chromatin structure in a sequence-dependent fashion. Being able to distinguish functional ncSNPs from those that are benign has important implications in identifying and treating disease.

# Methods

We look to incorporate various types of intra-genomic features into a single framework, to classify ncSNPs as functional or benign (i.e. multi-modal learning). Furthermore, we hope to bypass manual feature construction by utilizing deep learning, such that we can learn novel representations from raw genomic data. 

### Datasets:
-----
Given that our task is binary classification (functional ncSNP or not), we had to construct a positive and negative set. Our positive set consisted of ncSNPs from the GWAS (Genome Wide Association Studies) catalog. The noncoding GWAS catalog consists of 15,399 total ncSNPs, each of which being highly statistically significant and associated with a particular disease. Generally speaking, the noncoding GWAS catalog is the strongest set of regulatory variants available, only behind HGMD (Human Gene Mutation Database). Our negative set consisted of 15,300 randomly sampled ncSNPs from the 1000 genomes project. 

### Features:
-----

#### DNA Sequence

The motivation for using DNA sequence is to investigate whether functional ncSNPs affect sequence specificities in a manner different than those that are benign. We extract the DNA sequence from regions centered around each ncSNP. The sequence consists of four letters - A, C, G, and T, which correspond to each nucleic acid in DNA. We experimented with various sequence lengths, or in other words, the size of the window centered around each ncSNP. We used a 4-hot encoding scheme in order to featurize each sequence. Specifically, each sequence has 4 binary vectors associated with it, which correspond to presence or absence of the different nucleotides. For example, a DNA sequence of length 500, would be encoded as a 4 x 500 binary matrix.

#### Chromatin Accessibility

Functional ncSNPs should be in regions with high chromatin accessibility. This is because a ncSNP has to be located in open chromatin in order to be important. We used DNaseI signal derived from ENCODE for each of the DNA sequences we extracted. There is a chromatin accessibility value for each base pair. While it is generally known that ncSNPs affect chromatin accessibility, another goal was to identify by how much the variation of chromatin accessibility was explained by functional ncSNPs. 

#### Proximity to Regulatory and Evolutionarily Important Sites 






 




