# 🔍 Unsupervised Learning: Patient Subtyping for Pancreatic Cancer

This repository provides a rigorous computational framework for the unsupervised analysis of urinary biomarker data. By applying manifold learning and diverse clustering algorithms, this module moves beyond traditional diagnostic labels to identify latent, biologically significant patient subgroups within the Debernardi et al. (2020) dataset.

---

## 📂 Repository Structure

The project is organized to maintain a clear workflow from raw data ingestion to final rendered documentation.

```text
unsupervised-pancreatic-analysis/
├── .gitignore                  # Specifies untracked files to ignore
├── data/                       # Contains source biomarker data
│   └── Debernardi et al 2020 data.csv
├── README.md                   # Project overview and documentation
├── unsupervised_analysis.Rmd   # Primary analysis narrative and code
└── unsupervised_analysis.pdf   # Compiled analytical report

```

---

## 🛠️ Methodological Framework & Employed Models

To ensure high-fidelity subtyping, the analysis follows a multi-stage pipeline designed to handle high-dimensional biomarker profiles (LYVE1, REG1B, TFF1, Creatinine).

### 1. Dimensionality Reduction (Manifold Learning)

To visualize and understand the topological structure of the data, the following manifold learning techniques are employed:

* **Principal Component Analysis (PCA):** Implemented to perform linear orthogonal transformation, identifying the principal axes of variance.
* **t-Distributed Stochastic Neighbor Embedding (t-SNE):** Used to capture non-linear, local manifold structures by mapping high-dimensional similarities into a low-dimensional embedding.
* **Uniform Manifold Approximation and Projection (UMAP):** Employed for its ability to balance local and global topological preservation.

### 2. Clustering Engines

The analysis evaluates several algorithmic architectures to partition the patient population:

* **Partition-based Models:**
* **K-means:** Utilized to define $k=4$ clusters via iterative centroid minimization.
* **Partitioning Around Medoids (PAM / K-medoids):** Employed as a robust alternative to K-means using actual data points as centers.


* **Hierarchical Models:**
* **Agglomerative Clustering:** Applied using the **Ward.D2 linkage criterion** to minimize within-cluster variance.


* **Probabilistic & Soft Models:**
* **Gaussian Mixture Models (GMM):** Implemented to model data as a mixture of Gaussian distributions, providing probabilistic membership scores.
* **Fuzzy C-means:** Used to characterize the biological continuum by allowing partial membership across clusters.



---

## 📈 Validation, Stability, & Robustness

The reliability of the discovered clusters is verified through a rigorous internal validation suite:

* **Internal Metrics:** Silhouette widths are computed to assess cluster cohesion and geometric separation.
* **Stability Testing:** Bootstrap Jaccard similarity scores are calculated; observed scores of **0.90–0.97** confirm high reproducibility.
* **External Validation:** The Adjusted Rand Index (ARI) is used to quantify alignment with underlying clinical labels.

---

## 🧠 Strategic Insight

This unsupervised pipeline successfully recovers a cancer-enriched subgroup (Cluster 1) with **84.1% PDAC specificity** without utilizing supervised diagnostic labels. This demonstrates that the urinary biomarkers possess an intrinsic mathematical signal capable of delineating malignancy from health.

---

## 🚀 Future Work

To further enhance the clinical applicability and robustness of this subtyping framework, upcoming iterations of this project will focus on:

* **Multi-Omics Integration:** Incorporating auxiliary clinical metadata (e.g., patient age, smoking status, CA19-9 levels) to determine if cluster separation improves when accounting for physiological covariates.
* **Longitudinal Clustering:** Expanding the analysis to include time-series data to observe how cluster membership shifts as patients progress from benign conditions to malignancy.
* **Explainable AI (XAI):** Implementing SHAP or LIME-based interpretations for unsupervised models to elucidate which specific biomarker thresholds drive the formation of individual clusters.
* **External Validation:** Applying the established clustering model to independent, external datasets to verify the generalizability of the identified patient subtypes.

---

## 👤 Author

**MURIMIRO ISRAEL**

*Date: 2026-04-12*
