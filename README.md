# Titanic Exploratory Data Analysis

A Python and Jupyter Notebook project exploring the Titanic passenger dataset, including data quality checks, summary statistics, survival-rate comparisons, and visualizations.

## Project contents

| Path | Description |
| --- | --- |
| `dataset/Titanic-Dataset.csv` | Input dataset (891 rows and 12 columns) |
| `notebooks/titanic_eda.ipynb` | Exploratory analysis notebook |
| `outputs/Titanic-Dataset-cleaned.csv` | Existing cleaned-data export |
| `outputs/charts/survival_count.png` | Saved survival-count chart |
| `check_libraries.py` | Small script to verify analysis-library imports |

The notebook checks missing values and duplicates, fills missing `Age` values with the median and missing `Embarked` values with the mode, drops `Cabin`, calculates descriptive statistics and survival rates, and creates charts. The notebook writes a cleaned CSV to `dataset/Titanic-Dataset-cleaned.csv` when its cleaning cell is run. The existing export listed above is preserved as provided; it has 10 columns and omits `PassengerId`, while the notebook's cleaning cell only drops `Cabin` and therefore retains `PassengerId`.

## Findings in the notebook

The notebook's saved analysis outputs report an overall survival rate of **38.38%**. They also show higher survival rates for female passengers than male passengers (**74.20%** vs. **18.89%**) and for first-class passengers than third-class passengers (**62.96%** vs. **24.24%**). These are descriptive associations in this dataset, not evidence of causation.

## Setup

Python 3 and the packages in `requirements.txt` are needed.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

## Run the notebook

The notebook uses paths relative to its `notebooks/` directory. From the project root, launch Jupyter from that directory:

```powershell
cd notebooks
python -m notebook titanic_eda.ipynb
```

In VS Code, open the project folder, open `notebooks/titanic_eda.ipynb`, and use `notebooks/` as the notebook's working directory so the relative dataset and output paths resolve.

The notebook contains saved outputs from cells run out of order. Use **Restart Kernel and Run All** to regenerate them in sequence.

## Limitations and data notes

- This is an exploratory analysis of one historical dataset; it does not train a predictive model.
- The dataset includes passenger names and other passenger details.
- The repository does not currently document the dataset's source or redistribution terms. Verify those terms before publishing or redistributing the dataset.
- No project or dataset license is included. Add appropriate licensing only after confirming the rights to both the project and data.