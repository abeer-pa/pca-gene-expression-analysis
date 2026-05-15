# PCA on Gene Expression Data

This project performs Principal Component Analysis (PCA) on breast cancer gene expression data from GEO dataset GSE5325.

## Objectives

- Visualize XBP1 and GATA3 gene expression
- Compare ER+ and ER− breast cancer samples
- Perform PCA on gene expression data
- Project samples onto the first principal component (PC1)

## Dataset

Dataset source:
GEO accession: GSE5325

Files used:
- class.tsv
- filtered.tsv.gz
- columns.tsv.gz

## Methods

1. Extracted XBP1 and GATA3 expression values
2. Generated scatter plot of gene expression
3. Applied PCA using scikit-learn
4. Visualized projection onto PC1

## Results

The PCA projection demonstrates visible separation between ER+ and ER− breast cancer samples, indicating that PC1 captures biologically meaningful variation.

## Requirements

- Python 3
- pandas
- numpy
- matplotlib
- scikit-learn