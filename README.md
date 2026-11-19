# DVPD-S3 — Data Visualization, Optimization & Machine Learning Labs

Twelve labs covering the course syllabus: linear algebra for data
science, optimization foundations, convex optimization, stochastic
optimization, and metaheuristics — interleaved with the data-viz/ML
lab list (import & cleaning, EDA, plots, feature engineering,
correlation, time series, treemaps, dashboards).

## Lab index

| Lab | Topic | Folder |
| --- | --- | --- |
| 1 | Data loading & basic visualization | `Lab1/` |
| 2 | Matrix operations & linear algebra foundations | `Lab2/` |
| 3 | Eigenvalues, SVD & PCA | `Lab3/` |
| 4 | Distance measures, scaling, feature engineering, correlation | `Lab4/` |
| 5 | k-Nearest Neighbors | `Lab5/` |
| 6 | K-Means clustering | `Lab6/` |
| 7 | Decision trees | `Lab7/` |
| 8 | ML pipeline toolkit: EDA, time series, treemap, models, dashboard | `Lab8/` |
| 9 | Optimization foundations, least squares/LP, gradient descent | `Lab9/` |
| 10 | Convex sets & convex optimization | `Lab10/` |
| 11 | Stochastic optimization, random/grid search, local vs global | `Lab11/` |
| 12 | Metaheuristics capstone: GA & SA (head-to-head) + dashboard | `Lab12/` |

Each lab folder contains a `README.md` (objectives, syllabus mapping,
how to run, key outputs, inference) and a `main.ipynb` (teaching
notebook: hand-worked examples, from-scratch implementations checked
against library versions, plots, practice questions with answers).

## Syllabus coverage

| Unit | Labs |
| --- | --- |
| 1 — Linear algebra (matrices, eigen, SVD, PCA) | 2, 3, 4 |
| 2 — Optimization foundations (least squares, LP, choosing algorithms) | 8, 9 |
| 3 — Convex sets & convex optimization | 10 (9–10 groundwork) |
| 4 — Stochastic optimization & gradient descent | 9, 11 |
| 5 — Metaheuristics (GA, simulated annealing implemented; DE & PSO named) | 12 |
| Lab list: viz tools, cleaning, EDA, plots, feature engineering, correlation/covariance, time series, treemap, ML libraries, dashboard | 1, 2, 4, 6, 8, 12 |

## Setup & running

```bash
conda activate DVPD                 # numpy, pandas, matplotlib, scipy, scikit-learn
pip install scikit-learn nbclient   # if the env is missing them
jupyter lab                         # or: nvim LabN/main.ipynb
```

Open any lab's `main.ipynb` and run all cells top to bottom
(Kernel → Restart & Run All). Notebooks locate the repo root
automatically, so they work whether the kernel starts in the repo
root or inside the lab folder. Most labs are self-contained
(seeded synthetic data); Lab 2 uses its bundled `student.csv`, and
Labs 3–4 reuse it via the repo root.

Dataset-heavy scratch files from Lab 1 (`*.csv`) are kept as-is.
