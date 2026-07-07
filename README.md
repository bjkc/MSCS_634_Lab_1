# MSCS 634: Data Science Lab Assignment 1

## Project Purpose
The primary purpose of this lab was to implement core data science workflows using a Python-based interactive notebook. The tasks covered end-to-end data pipelines, including custom dataset construction, exploratory data visualizations, rule-based missing value imputation, algorithmic outlier trimming via the Interquartile Range (IQR) method, data dimensionality reduction, and fundamental statistical metrics mapping.

## Key Insights From Visualizations & Statistics
* **Data Visualizations:** The initial scatter plot highlighted an extreme baseline skewness caused by artificial data injection, which was later isolated via a custom box plot visualization showing a major anomaly sitting far outside normal distribution zones.
* **Statistical Metrics:** Running multi-variable correlation analysis highlighted a very weak correlation score between our units sold metric and standard revenue rows, signaling high data dispersion. Once Min-Max normalizations were scaled to standard boundary caps (0.0 to 1.0), the dataset was structured effectively for predictive machine learning models.

## Challenges & Engineering Decisions
* **Environment Path Restrictions:** Encountered Mac-specific ZSH Shell path disconnects when trying to call local Jupyter packages globally via terminal lines.
* **Resolution Strategy:** Migrated the project runtime interface directly into an isolated Visual Studio Code workspace environment using customized internal kernel hooks (`!pip install`) to forcefully resolve environment dependency structures.
* **Data Cleaning Approximations:** Decided to apply robust median imputations for units sold to limit structural variance skews, while using column averages (mean metrics) for revenue arrays.
