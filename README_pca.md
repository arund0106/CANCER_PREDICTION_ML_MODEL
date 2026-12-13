# 🔬 Breast Cancer Data Analysis using PCA (Principal Component Analysis)

An unsupervised machine learning project that uses **Principal Component Analysis (PCA)** to reduce 30 tumor measurements to just 2 dimensions, and visualizes how **malignant** and **benign** tumors separate.

---

## 📌 Overview

The dataset describes tumors using 30 numeric measurements, which is hard to visualize or interpret directly. PCA compresses these 30 features into a small number of new features (principal components) that keep as much of the original information as possible.

This project:
- Prepares and standardizes the data
- Reduces 30 features to 2 principal components
- Plots the tumors in 2D, colored by diagnosis
- Examines which original features drive each component

**Workflow:** Load data → Clean → Standardize → Apply PCA → Visualize → Interpret components

---

## 📂 Dataset

| Item | Details |
|---|---|
| File | `cancer_data.csv` (Breast Cancer Wisconsin diagnostic dataset) |
| Records | 569 patients |
| Features | 30 numeric measurements |
| Target | `diagnosis`: Malignant (M) or Benign (B) |
| Class balance | 357 benign (63%), 212 malignant (37%) |
| Missing values | None in the measurement columns |

The 30 features are 10 properties of the cell nuclei (radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension), each recorded as a **mean**, **standard error** and **worst** value.

---

## 📚 Libraries

| Library | Purpose |
|---|---|
| **Pandas** | Data loading and cleaning |
| **NumPy** | Numerical operations |
| **Scikit-learn** | `StandardScaler` and `PCA` |
| **Matplotlib** | Scatter plot |
| **Seaborn** | Heatmap of component loadings |

---

## 🔄 Steps

1. **Data understanding:** checked shape (569 rows), data types, summary statistics and missing values
2. **Data cleaning**
   - Dropped the empty `Unnamed: 32` column
   - Dropped the `id` column, since it carries no information
   - Encoded the diagnosis: Malignant = 0, Benign = 1
3. **Separating features and target:** `X` holds the 30 measurements and `y` holds the diagnosis (used only to color the plot)
4. **Standardization:** applied `StandardScaler` so every feature has a mean of 0 and a standard deviation of 1. This is essential for PCA, because features such as `area` (hundreds) would otherwise dominate small ones such as `smoothness` (fractions).
5. **PCA:** reduced the 30 standardized features to **2 principal components**
6. **Visualization:** plotted all patients on the two components, colored by diagnosis
7. **Interpretation:** built a heatmap of the component loadings to see which original features contribute to each component

---

## 📈 Results

| Component | Variance explained |
|---|---|
| **PC1** | 44.3% |
| **PC2** | 19.0% |
| **Total (2 components)** | **63.2%** |

*Two components capture about 63% of the information in all 30 features.*

**Key takeaways**
- **Malignant and benign tumors separate well along PC1.** Benign tumors cluster tightly on the left, while malignant tumors are more spread out on the right. A small area in the middle overlaps.
- **PC1 reflects overall tumor size and irregularity.** The strongest contributors are `concave points_mean`, `concavity_mean`, `concave points_worst` and `compactness_mean`
- **PC2 contrasts texture-like and size measures.** `fractal_dimension` features push it up, while `radius` and `area` features pull it down
- Many of the 30 features are highly correlated, which is why so few components capture so much of the information

### 🔭 Next Steps
- [ ] Print `pca.explained_variance_ratio_` in the notebook and plot a **scree plot** (cumulative variance) to choose the number of components. For reference, about 7 components capture 90% of the variance and 10 capture 95%.
- [ ] Train a classifier (Logistic Regression, KNN or SVM) on the principal components and compare accuracy with using all 30 features
- [ ] Try 3 components with a 3D plot

---

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**2. Install the required libraries**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

**3. Launch the notebook**
```bash
jupyter notebook PCA_ML.ipynb
```
Run all cells from top to bottom. Keep `cancer_data.csv` in the same folder as the notebook.

---

## 📁 Project Structure

```
├── cancer_data.csv    # Dataset
├── PCA_ML.ipynb       # Notebook (cleaning, scaling, PCA, visualization)
└── README.md
```

---

## 👤 Author

**Arun D**
🔗 [www.linkedin.com/in/arun-durai-d162005](https://www.linkedin.com/in/arun-durai-d162005)
