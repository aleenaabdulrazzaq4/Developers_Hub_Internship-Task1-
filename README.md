# Developers_Hub_Internship-Task1-
Iris dataset exploration and visualization using pandas, seaborn, and matplotlib
# Task 1: Exploring and Visualizing the Iris Dataset

**DevelopersHub Corporation — AI/ML Engineering Internship**

---

## Objective
Load, inspect, and visualize the Iris dataset to understand data trends, distributions, and relationships between features.

---

## Dataset
- **Name:** Iris Dataset
- **Source:** Built into the `seaborn` Python library (no manual download required)
- **Size:** 150 samples, 5 columns
- **Features:** Sepal Length, Sepal Width, Petal Length, Petal Width (all in cm)
- **Target:** Species — Iris setosa, Iris versicolor, Iris virginica

---

## Libraries Used
- `pandas` — data loading and inspection
- `seaborn` — dataset loading and visualizations
- `matplotlib` — plotting

---

## Key Findings
- Dataset is clean with no missing values and balanced with 50 samples per species
- Setosa is the easiest species to identify — its petal dimensions are significantly smaller
- Petal length and petal width are the most useful features for distinguishing all 3 species
- Petal length and petal width are highly correlated (r = 0.96)

---

## Skills Learned
- Loading and inspecting real datasets using pandas
- Reading summary statistics with `.info()` and `.describe()`
- Creating scatter plots, histograms, box plots, and heatmaps
- Identifying outliers and feature correlations visually
- Drawing data-driven conclusions from visualizations
