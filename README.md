# Exchange Rate Data Analytics & Prediction

A Python-based project for analysing historical exchange-rate data and comparing machine-learning models. The notebook includes data cleaning, exploratory data analysis (EDA), statistics, correlation analysis, PCA, trend analysis, feature importance, regression, and classification.

> **Scope:** Models predict the next recorded observation in a selected currency series. This is not necessarily the next calendar month's rate and is not a guaranteed market forecast. The notebook includes TabM and an optional TabFM experiment; it does not implement TabNet.

## 1. Project files

Keep these files in the same folder:

```text
Exchange-Rate-Project/
├── Final_project.ipynb
├── dataset.csv
└── Project_Results/       # Created automatically
```

- `Final_project.ipynb` — main project notebook.
- `dataset.csv` — input dataset (the filename is expected exactly).
- `Project_Results/` — generated reports, tables, predictions, and plots.

## 2. Dataset

The supplied CSV contains **40,669 rows and 10 columns**, including observation date, exchange-rate value, series identifiers, units, and observation status.

The date and value fields have no missing entries. The optional `Observation Status Comment` field contains missing values. The notebook cleans and prepares the data without creating exchange-rate observations.

## 3. Requirements

The notebook is designed for **Google Colab**. A local Python/Jupyter environment can also be used.

Install the required packages:

```bash
pip install scipy seaborn scikit-learn xgboost tabm
pip install "tabfm[pytorch]"
```

The project also uses pandas, NumPy, Matplotlib, and PyTorch.

## 4. Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Final_project.ipynb`.
3. Upload `dataset.csv` to the Colab Files panel, or place it in Google Drive.
4. Run the notebook cells from top to bottom, starting with the installation cells.
5. Run the main workflow before the later model, trend, and feature-importance sections.
6. Run the TabM and optional TabFM experiments if required.
7. Find the generated files in `Project_Results/` and download them if needed.

A GPU is optional for the standard scikit-learn workflows. Use a supported GPU runtime for the TabM experiment when available.

## 5. Run locally

1. Install Python and Jupyter Notebook.
2. Place `Final_project.ipynb` and `dataset.csv` in the same folder.
3. Install the packages listed above, plus the basic libraries if needed:

```bash
python -m pip install pandas numpy matplotlib jupyter
```

4. Start Jupyter:

```bash
jupyter notebook
```

5. Open the notebook and run the cells in order.

On Windows, if `python` is not recognised, try `py -m pip` after installing Python and enabling **Add Python to PATH**.

## 6. Project workflow

The notebook covers:

- Data loading, inspection, cleaning, and preprocessing
- Descriptive statistics, visualisations, and correlation analysis
- PCA and dimensionality reduction
- Time-series lag feature creation
- Regression and classification model comparisons
- Chronological validation and performance metrics
- Trend analysis and feature importance
- Additional TabM and optional TabFM experiments

## 7. Modelling and evaluation

**Regression:** Predicts the next recorded exchange-rate value. Models include Linear Regression, Decision Tree, Random Forest, Bagging, AdaBoost, Gradient Boosting, SVR, and MLP.

Metrics: MAE, MSE, RMSE, and R².

**Classification:** Predicts whether the next observation increases (`1`) or stays the same/decreases (`0`). A separate three-class direction experiment is also included.

Metrics: accuracy, precision, recall, F1-score, and confusion matrix.

The main time-series evaluation uses a chronological **80/20 train-test split** and `TimeSeriesSplit`. Random splitting and KFold are demonstrations, not the primary time-series evaluation.

## 8. Results

The notebook creates `Project_Results/` automatically. Depending on which sections run successfully, it may contain:

- Cleaned data and data-quality reports
- Statistics, correlations, and PCA outputs
- Model comparison tables and predictions
- Classification reports and confusion matrices
- Actual-versus-predicted and residual plots
- Trend summaries and visualisations
- Feature-importance results
- TabM/TabFM experiment outputs

## 9. Notes and limitations

- Results depend on the dataset, selected series, time period, and validation method.
- The next recorded observation is not always the next calendar month.
- Historical model performance does not guarantee future results or provide financial advice.
- Consider precision, recall, F1-score, and the confusion matrix alongside classification accuracy.
- Scaling and other learned preprocessing steps should be fitted on training data only.
- TabM and TabFM are additional experiments; the main analysis does not depend on them.

## Project information

- **Project:** Exchange Rate Data Analytics & Prediction
- **Input:** `dataset.csv`
- **Notebook:** `Final_project.ipynb`
- **Environment:** Google Colab / Python
- **Tools:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, XGBoost, PyTorch, TabM, and optional TabFM
- **Author:** Syed Zohaib Ali
- **Course / Institution:** DATA ANALYTICS /NED UNIVERSITY
