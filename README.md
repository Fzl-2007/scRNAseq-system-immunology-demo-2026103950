# scRNAseq-system-immunology-demo-2026103950

## Project overview

This repository contains R scripts for a basic scRNA-seq analysis workflow using Seurat.

The project is designed for medical omics and systems immunology research, especially for immune cell heterogeneity analysis, quality control, clustering and marker gene visualization.

## Research field

Medical omics and systems immunology.

## Analysis workflow

This demo contains two R scripts:

1.`01_create_seurat_object.R`
  Load 10X Genomics scRNA-seq data and create a Seurat object.

2.`02_qc_cluster_marker.R`
  Perform quality control, normalization, dimensional reduction, clustering, UMAP visualization marker gene analysis and immune marker visualization.

## Directory structure 

```text
scRNAseq-system-immunology-demo-2026103950/ 
│ 
├── README.md 
├── .gitignore 
│
├── scripts/
│  ├── 01_create_seurat_object.R 
│  └── 02_qc_cluster_marker.R 
│
├── data/
│  ├── raw/
│  └── metadata/ 
│  
├── results/
│  ├── objects/ 
│  └── tables/
│ 
├── figures/ 
│  └── figure1/ 
│ 
└── docs/ 
   └── analysis_notes.md
## Input data

The expected input data are 10X Genomics formatted files stored locally in:

`data/raw/filtered_feature_bc_matrix/`

This folder usually contains:
1. barcodes.tsv.gz
2. features.tsv.gz
3. matrix.mtx.gz

## Running order

1. Rscript scripts/01_create_seurat_object.R
2. Rscript scripts/02_qc_cluster_marker.R
## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub.

This repository is used to store code, documentation and small result files only.