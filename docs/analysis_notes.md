# Analysis notes

## Project

scRNAseq-system-immunology-demo-学号

## Research field

Medical omics and systems immunology

## Data type

Single-cell RNA-seq

## Main software

- R
- Seurat
- dplyr
- ggplot2
- patchwork

## Input data

The input data should be stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
# ===================== Parameters =====================
# QC parameters
# min.cells = 3
# min.features = 200
# nFeature_RNA > 200 & nFeature_RNA < 6000
# percent.mt < 15

# Dimensional reduction and clustering
# Variable genes = 3000
# PCA dimensions = 1:30
# Resolution = 0.5
# UMAP dimensions = 1:30

# Marker gene analysis
# only.pos = TRUE
# min.pct = 0.25
# logfc.threshold = 0.25
# =====================================================