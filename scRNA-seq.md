Dedicated page for scRNA-seq annotation of expression data.

# Introduction

scRNA-seq allows to access the transcriptome heterogeneity at cell levels, describing cell types.

https://www.nature.com/articles/s41368-021-00146-0

There are many protocols to generate scRNA-seq libraries, but all follow the same [workflow](https://www.nature.com/articles/s41587-020-00744-z/figures/1):


* cell isolation

* library preparation

* sequencing

# scRNA-seq annotation

We started with full-lenght (FL) scRNA-seq annotation, because the library preparation is closely related to the one for bulk RNA-seq.
But many interesting datasets are generated from target-based (TB) scRNA-seq, and we adapted our annotation process to capture this type of scRNA-seq too.
## cell isolation
This step is crucial to follow the general bgee rules of normality. 
* We do not accept cells from culture or cell lines. 
* The ideal isolation protocol is FACS or any flow cytometry protocols that isolate cells from tissues, rather in a mechanical way.
* We do not accept CRE-inducible protocols that involve injection of inducers such as tamoxifen to activate reporter genes.
* We do accept transgenic cells with GFP reporter


As part of the improvement of our annotation process, we report 'genotype' in the FL and TB annotation files in addition to the strain information.

## FLRNA-seq (full-length RNA-seq)

### currently accepted protocols
 * Smart-seq

 * Smart-seq2

## TBRNA-seq (target-based RNA-seq)

### currently accepted protocols

 * 10X Genomics

