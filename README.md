# Unsupervised Learning Analysis of Urinary Biomarkers for Pancreatic Cancer

## Project Overview
This project applies unsupervised machine learning methods to the Debernardi et al. (2020) urinary biomarker dataset to identify naturally occurring patient subgroups based on biomarker profiles and demographic characteristics, independent of known diagnosis labels.

## Dataset
The dataset contains 590 patients with measurements of four urinary biomarkers (creatinine, LYVE1, REG1B, TFF1), age, sex, and diagnosis (healthy, benign pancreatic condition, or pancreatic ductal adenocarcinoma). Source: Debernardi et al., PLOS Medicine, 2020.

## Methods
- Data preprocessing: outlier correction, log transformation, standardisation
- Dimensionality reduction: PCA, t-SNE, UMAP
- Hierarchical clustering: single, complete, average, and Ward.D2 linkage
- Partition-based clustering: K-means, K-medoids (PAM)
- Soft clustering: fuzzy c-means
- Model-based clustering: Gaussian mixture models
- Internal validation: silhouette width, Dunn index
- External validation: adjusted Rand index with true diagnosis
- Stability assessment: bootstrap Jaccard similarity

## Key Findings
- Ward.D2 hierarchical clustering and K-means both identified four coherent patient subgroups
- One cluster was strongly enriched for PDAC (84.1% cancer), another predominantly healthy (62.7%)
- K-means clusters demonstrated high bootstrap stability (Jaccard > 0.90)
- Substantial biomarker overlap between benign and healthy groups reflects biological continuity

## R Packages Required
ggplot2, factoextra, cluster, mclust, e1071, fpc, Rtsne, umap, dendextend, fitdistrplus

## How to Run
Open `unsupervised_analysis.Rmd` in RStudio and knit to PDF or HTML.