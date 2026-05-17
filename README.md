# 🧬 Spatial Transcriptomics Analysis Assignment

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Scanpy](https://img.shields.io/badge/Scanpy-1.9+-green.svg)](https://scanpy.readthedocs.io)
[![Squidpy](https://img.shields.io/badge/Squidpy-1.2+-orange.svg)](https://squidpy.readthedocs.io)
[![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow.svg)](https://colab.research.google.com)

---

## 📌 Overview

This assignment explores **Spatial Transcriptomics** — a cutting-edge genomics technique that maps gene expression data directly onto tissue sections, revealing *where* genes are active in a tissue, not just *which* genes are expressed.

The analysis covers three different 10x Genomics spatial platforms using **mouse brain** tissue datasets:

| Task | Platform | Dataset | Technology |
|------|----------|---------|------------|
| Task 1 | Visium H&E | Mouse Brain Sagittal Posterior | H&E staining |
| Task 2 | Visium FFPE | Mouse Brain FFPE | Fluorescence |
| Task 3 | Visium IF | Mouse Brain IF | Immunofluorescence (Xenium-style) |

---

## 🛠️ Tools & Libraries

| Library | Purpose |
|---------|---------|
| `scanpy` | Single-cell analysis, QC, clustering, UMAP |
| `squidpy` | Spatial data loading, spatial statistics |
| `anndata` | Data structure for annotated matrices |
| `matplotlib` | Plotting and visualization |
| `seaborn` | Statistical graphics |
| `leidenalg` | Leiden graph clustering algorithm |

---

## 🔬 Analysis Pipeline

Each dataset goes through the same standardized pipeline:

```
Raw Data → QC Filtering → Normalization → Feature Selection
    → PCA → Neighbor Graph → UMAP → Leiden Clustering → Marker Genes
```

### Step-by-step:

1. **Data Loading** — Load Visium datasets via `scanpy` / `squidpy`
2. **Quality Control** — Identify mitochondrial genes, compute QC metrics (n_genes, total_counts, pct_counts_mt)
3. **Filtering** — Remove low-quality spots (min 200 genes, <20% mitochondrial reads)
4. **Normalization** — Normalize to 10,000 counts per spot, log1p transform
5. **Feature Selection** — Select top 2,000 highly variable genes (Seurat flavor)
6. **Dimensionality Reduction** — PCA (50 components), select top 15 PCs
7. **Clustering** — Build neighbor graph, run UMAP + Leiden clustering (resolution=0.5)
8. **Marker Genes** — Wilcoxon rank-sum test to find top marker genes per cluster
9. **Spatial Visualization** — Overlay clusters onto tissue image

---

## 📁 Repository Structure

```
spatial-transcriptomics-assignment/
│
├── README.md                    # This file
├── Untitled26.ipynb             # Main analysis notebook
│
├── results/
│   ├── task3_HE.h5ad            # Saved AnnData — H&E dataset
│   ├── task2_fluorescence.h5ad  # Saved AnnData — Fluorescence dataset
│   └── task4_xenium.h5ad        # Saved AnnData — Xenium IF dataset
│
└── figures/                     # Output plots (UMAP, spatial, QC violin plots)
```

---

## ▶️ How to Run

### Option 1: Google Colab (Recommended)

1. Open the notebook in Google Colab
2. Run the first cell to install dependencies:
```bash
pip install scanpy squidpy anndata matplotlib seaborn leidenalg igraph
```
3. Run all cells in order

### Option 2: Local Environment

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install scanpy squidpy anndata matplotlib seaborn leidenalg igraph

# Launch Jupyter
jupyter notebook Untitled26.ipynb
```

---

## 📊 Key Results

- **H&E Mouse Brain**: Identified distinct spatial clusters corresponding to anatomical brain regions
- **Fluorescence Dataset**: Successfully clustered FFPE mouse brain tissue with spatial overlay
- **Xenium IF Dataset**: Applied the same pipeline to immunofluorescence spatial data

Each dataset yielded multiple Leiden clusters visible both in UMAP space and overlaid on the tissue image.

---

## 📚 References

- [Scanpy Documentation](https://scanpy.readthedocs.io)
- [Squidpy Documentation](https://squidpy.readthedocs.io)
- [10x Genomics Visium](https://www.10xgenomics.com/products/spatial-gene-expression)
- Wolf et al. (2018) *SCANPY: large-scale single-cell gene expression data analysis* — Genome Biology
- Palla et al. (2022) *Squidpy: a scalable framework for spatial omics analysis* — Nature Methods

---

## 👤 Author

**[Your Name]**  
Spatial Transcriptomics Assignment  
[Your Institution / Course Name]  
[Date]
