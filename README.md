# Exchange Rate Data Analytics & Prediction

A Python-based data analytics and machine-learning project for exploring historical exchange-rate data and comparing predictive models. The main workflow is provided as a Jupyter notebook and is designed to run in Google Colab or a local Python environment.

> **Important:** The models predict the next recorded observation in a selected currency series. That observation is not necessarily the next calendar month, and the output should not be treated as a guaranteed market forecast or financial advice.

## Project files

Keep the following files together in the project directory:

```text
Exchange-Rate-Data-Analytics-Prediction/
├── Final_project.ipynb
├── dataset.csv
├── requirements.txt
└── Project_Results/       # Generated automatically
```

| File / folder | Description |
|---|---|
| `Final_project.ipynb` | Main notebook containing data analysis and model experiments |
| `dataset.csv` | Historical exchange-rate dataset used as input |
| `requirements.txt` | Python dependencies for the project |
| `Project_Results/` | Output folder created by the notebook for reports, tables, predictions, and plots |

## Dataset

The supplied CSV contains **40,669 rows and 10 columns**. It includes observation dates, exchange-rate values, series identifiers and names, units, sequence numbers, and observation-status information.

The date and exchange-rate value fields are populated in the supplied dataset. The optional `Observation Status Comment` field may contain blank values. The notebook performs data inspection, cleaning, and preprocessing before analysis.

The notebook expects the input file to be named exactly:

```text
dataset.csv
```

## Requirements

- Python 3.9 or later (a compatible Python environment is required by the installed package versions)
- Jupyter Notebook / JupyterLab, or Google Colab
- Packages listed in `requirements.txt`

Install the dependencies locally with:

```bash
python -m pip install -r requirements.txt
```

If you are using Google Colab, run the notebook's installation cells first. Some experiments use PyTorch and the TabM package; the optional TabFM experiment has additional PyTorch-related dependencies. A GPU is optional for the standard scikit-learn workflow, but can be useful for deep-learning-based experiments.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Final_project.ipynb`.
3. Upload `dataset.csv` using the Colab Files panel, or make it available from Google Drive.
4. Run the notebook cells in order, starting with the dependency-installation cells.
5. Complete the main data-analysis workflow before running the later modelling, trend-analysis, and feature-importance sections.
6. Run the TabM and optional TabFM experiments if you need those additional comparisons.
7. Find generated outputs in `Project_Results/`.

## Run locally

1. Install Python and Jupyter Notebook.
2. Clone or download this repository.
3. Ensure `Final_project.ipynb`, `dataset.csv`, and `requirements.txt` are in the project directory.
4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `Final_project.ipynb` and execute the cells from top to bottom.

On Windows, use `py -m pip install -r requirements.txt` if the `python` command is not recognised. If package installation fails, check that your Python version is compatible with the package and PyTorch versions you are installing.

## Project workflow

The notebook includes the following analysis stages:

- Data loading, inspection, cleaning, and preprocessing
- Descriptive statistics and exploratory data analysis (EDA)
- Data visualisation and correlation analysis
- Principal Component Analysis (PCA) and dimensionality reduction
- Time-series lag-feature creation
- Regression and classification model comparisons
- Chronological train/test evaluation and cross-validation
- Trend analysis and feature-importance analysis
- Additional TabM and optional TabFM experiments

## Machine-learning tasks

### Regression

The regression task estimates the next recorded exchange-rate value for a selected series.

Models explored include:

- Linear Regression
- Decision Tree
- Random Forest
- Bagging
- AdaBoost
- Gradient Boosting
- Support Vector Regression (SVR)
- Multi-Layer Perceptron (MLP)

Regression metrics include **MAE**, **MSE**, **RMSE**, and **R²**.

### Classification

The binary classification task predicts whether the next recorded observation increases (`1`) or stays the same / decreases (`0`). A separate three-class direction experiment is also included.

Classification evaluation includes **accuracy**, **precision**, **recall**, **F1-score**, and the **confusion matrix**.

### Evaluation approach

The main time-series evaluation uses a chronological **80/20 train-test split** and `TimeSeriesSplit`. Random splitting and ordinary K-Fold examples are demonstrations; they should not be interpreted as the primary time-series validation strategy.

## Generated results

The notebook creates the `Project_Results/` directory automatically. Depending on which notebook sections complete successfully, it can contain:

- Cleaned datasets and data-quality summaries
- Descriptive statistics and correlation outputs
- PCA results
- Model comparison tables and predictions
- Classification reports and confusion matrices
- Actual-versus-predicted and residual plots
- Trend summaries and visualisations
- Feature-importance outputs
- TabM / TabFM experiment outputs

## Limitations and notes

- Model results depend on the selected currency series, dataset period, preprocessing, and validation method.
- The next recorded observation is not guaranteed to represent the next calendar month.
- Historical model performance does not guarantee future predictive performance.
- Exchange rates are affected by many external economic and geopolitical factors that may not be represented in the dataset.
- For classification, review precision, recall, F1-score, and the confusion matrix rather than relying on accuracy alone.
- Learned preprocessing steps, including scaling, should be fitted on training data only to avoid data leakage.
- TabM and TabFM are additional experiments; the main analysis workflow does not depend on them.
- The project is for educational and analytical purposes, not investment or trading advice.

## Project information

- **Project:** Exchange Rate Data Analytics & Prediction
- **Author:** Syed Zohaib Ali
- **Course / Institution:** Data Analytics / NED University
- **Notebook:** `Final_project.ipynb`
- **Dataset:** `dataset.csv`
- **Environment:** Google Colab / Python / Jupyter
- **Core libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, XGBoost, PyTorch, and TabM
- **Optional experiment:** TabFM
