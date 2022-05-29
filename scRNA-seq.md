Dedicated page for scRNA-seq expression data annotation.

# Introduction

scRNA-seq allows to access the transcriptome heterogeneity at cell levels, describing cell types.

https://www.nature.com/articles/s41368-021-00146-0

There are many protocols to generate scRNA-seq libraries, but all follow the same [workflow](https://www.nature.com/articles/s41587-020-00744-z/figures/1):


* cell isolation

* library preparation

* sequencing

# scRNA-seq annotation

We started with full-length (FL) scRNA-seq annotation, because the library preparation is closely related to the one for bulk RNA-seq.
But many interesting datasets are generated from target-based (TB) scRNA-seq, and we adapted our annotation process to capture this type of scRNA-seq too.
## cell isolation
This step is crucial to follow the general bgee rules of normality. 

* The ideal isolation protocol is FACS or any flow cytometry protocols that isolate cells from tissues, rather in a mechanical way.
* We do accept transgenic cells with constitutive reporter genes (e.g. GFP, YFP, dtTomato) if big gain of interesting samples

> * We do not accept induction lines: CRE-inducible protocols that involve injection of inducers such as tamoxifen to activate reporter genes are rejected
> * We do not accept cells from culture or cell lines. 


As part of the improvement of our annotation process, we report 'genotype' in the FL and TB annotation files in addition to the strain information.

## scRNASeqFL (full-length scRNA-seq)

Full-length scRNA-seq libraries are single-cell libraries that each contains a unique cell type. The cell type is either know a priori, or can be defined more precisely a posteriori by clustering.

### currently accepted protocols
 * Smart-seq

 * Smart-seq2

## scRNASeqTB (target-based scRNA-seq)

Target-based scRNA-seq libraries are single-cell libraries that each contains more than a cell type, and to report and further annotate each cell types, it is necessary to have **barcodes**/UMI linked to each individual cells. See [here](https://training.galaxyproject.org/training-material/topics/transcriptomics/tutorials/scrna-umis/tutorial.html) detailed information about barcodes.

It may happen that the same barcode reports different cell types in the same experiment: such case is normal, as the number of available barcodes is somehow limited. However inside a library, each barcode has to be unique to a cell type.

A clustering information may be associated to target-based experiment and allow to define precise cell types.

### currently accepted protocols

 * 10X Genomics: it exists different version that we report in file scRNASeqTBLibrary.tsv, column AE 'whiteList' (so far only 'whiteList' = v2 is accepted (?))

 * CEL-seq2

 * Drop-seq

