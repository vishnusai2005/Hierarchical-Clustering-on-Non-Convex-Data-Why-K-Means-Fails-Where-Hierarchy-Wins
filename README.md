# 🌙 Hierarchical Clustering on Non-Convex Data — Why K-Means Fails Where Hierarchy Wins

**An unsupervised learning case study proving that the *shape* of your data — not just the number of clusters — should dictate the algorithm you choose.**

![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Hierarchical%20Clustering-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

---

## 💡 TL;DR

Two clustering algorithms. One dataset shaped like interleaving crescent moons. Only one of them gets it right.

This project is a focused, visual experiment that answers a question every data scientist eventually has to defend in a meeting: **"Why didn't you just use K-Means?"** It benchmarks **K-Means** against **Hierarchical (Agglomerative) Clustering**, dissects *why* centroid-based clustering breaks down on non-convex data, and shows how the choice of **linkage criterion** (single, complete, ward) can make or break a clustering pipeline — using nothing but geometry and distance.

---

## 🎯 Why This Matters (Beyond the Notebook)

Real-world data is rarely made of neat, round blobs. Customer segments, fraud rings, geospatial hotspots, and anomaly clusters often twist, curve, and interleave — much like the two moons in this dataset. Choosing an algorithm that *assumes* spherical clusters (like K-Means) on data like this doesn't just underperform — it produces **confidently wrong answers** that look fine on a scatter plot until you check them against ground truth.

This project demonstrates the engineering judgment behind that choice: knowing when an algorithm's core assumptions match the problem, not just knowing how to call `.fit()`.

---

## 🧪 The Experiment

**Dataset:** [`make_moons`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_moons.html) from scikit-learn — 1,000 samples across two interleaving crescents, with 5% Gaussian noise, a synthetic benchmark purpose-built to expose the weaknesses of centroid-based clustering.

### Step 1 — Establish the Baseline
![Raw Moons Dataset](images/01_raw_moons_dataset.png)

Two non-convex, non-linearly-separable clusters — the kind no straight boundary or centroid can cleanly divide.

### Step 2 — Try K-Means (k = 2) and Watch It Fail
![K-Means Failure](images/02_kmeans_failure.png)

K-Means partitions space using Euclidean distance to centroids, which implicitly assumes **spherical, convex clusters**. On interleaved crescents, it slices the data with a near-vertical boundary — mixing both moons together and producing two clusters that mean nothing in the context of the true structure. This is the failure mode this whole project is built to expose.

### Step 3 — Build the Hierarchy
![Dendrogram](images/03_dendrogram.png)

A dendrogram built with Ward linkage reveals the full nested merge structure of the data, one pairwise fusion at a time. Horizontal cut-lines at different heights (7, 12, 18) illustrate how the *same* hierarchy can be sliced into a different number of clusters depending on where you cut — a level of interpretability K-Means simply doesn't offer.

### Step 4 — Apply Agglomerative Clustering with Single Linkage
![Single Linkage Success](images/04_single_linkage_success.png)

Switching to **single linkage** — which merges clusters based on their *closest* points rather than their centroids — lets the algorithm "chain" along the curve of each moon. The result: a **near-perfect recovery of the true crescent shapes**, something no centroid-based method could achieve on this data.

### Step 5 — Stress-Test the Linkage Criterion Itself
![Linkage Comparison](images/05_linkage_comparison.png)

Running Single, Complete, and Ward linkage side by side proves the point isn't "hierarchical clustering is better" — it's that **linkage choice is a first-class modeling decision**:
- **Single linkage** → correctly traces both crescents end to end.
- **Complete linkage** → collapses under the same convexity assumption as K-Means, splitting the moons incorrectly.
- **Ward linkage** → also fails, since it minimizes within-cluster variance and implicitly favors compact, round clusters.

---

## 🔑 Key Takeaway

> **The algorithm isn't the model — the assumption behind it is.**
> K-Means and Ward/Complete linkage all fail here for the *same underlying reason*: they define a cluster by proximity to a center or by compactness. Single linkage succeeds because it defines a cluster by **connectivity** — which is what this dataset's geometry actually requires. Knowing which assumption fits which problem is the difference between a model that looks like it works and one that actually does.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.14 |
| ML / Clustering | `scikit-learn` (`KMeans`, `AgglomerativeClustering`, `silhouette_score`) |
| Hierarchical Analysis | `scipy.cluster.hierarchy` (`linkage`, `dendrogram`) |
| Data Generation | `sklearn.datasets.make_moons` |
| Visualization | `matplotlib` |

---

## 📂 Repository Structure

```
make_moons_hierarchical_clustering/
├── make_moons_hirerachial_clustering.ipynb   # Full analysis notebook
├── images/                                   # Exported result visualizations
│   ├── 01_raw_moons_dataset.png
│   ├── 02_kmeans_failure.png
│   ├── 03_dendrogram.png
│   ├── 04_single_linkage_success.png
│   └── 05_linkage_comparison.png
└── README.md
```

---

## 🚀 Run It Yourself

```bash
git clone https://github.com/vishnusai2005/make_moons_hierarchical_clustering.git
cd make_moons_hierarchical_clustering
pip install scikit-learn scipy matplotlib
jupyter notebook make_moons_hirerachial_clustering.ipynb
```

---

## 📈 What This Project Signals

- Solid grounding in **unsupervised learning fundamentals** — not just applying algorithms, but understanding their geometric assumptions.
- Ability to **diagnose model failure** rather than just report accuracy metrics.
- Comfort with **hierarchical methods and linkage criteria**, an area many practitioners only learn about in theory.
- Clear, visual, business-readable communication of a technical result — the same skill needed to explain *why a model choice matters* to a non-technical stakeholder.

---

## 👤 About Me

**Vydhyam Vishnusai** — Final-year B.Tech CSE (AI & ML) student building a portfolio of applied machine learning projects, from classical ML pipelines to LLM-based agents.

- 💻 GitHub: [github.com/vishnusai2005](https://github.com/vishnusai2005)
- 🔗 LinkedIn: [linkedin.com/in/vishnusai-vydhyam](https://linkedin.com/in/vishnusai-vydhyam)
- 🤗 Hugging Face: [huggingface.co/v2005](https://huggingface.co/v2005)
- 🐦 X (Twitter): [@VishnusaiSaii](https://x.com/VishnusaiSaii)

*Open to AI/ML internship and entry-level opportunities.*
