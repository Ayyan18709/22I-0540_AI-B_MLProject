# Flight Delay ML Project

This repository contains a notebook-based machine learning project for flight delay prediction.  
It includes preprocessing, visualization, model building, optimization, and Kaggle submission generation.

## Project Overview

The main workflow is implemented in:

- `i220540_AyyanAhmad.ipynb`

Inside the notebook, the pipeline covers:

- Data preprocessing and cleaning
- Feature engineering
- Visualization and exploratory analysis
- Model training for:
  - Binary classification
  - Multi-class classification
  - Regression
- Optional hyperparameter optimization (`GridSearchCV`)
- Kaggle-style submission file creation

## Repository Contents

- `i220540_AyyanAhmad.ipynb` - Main notebook and complete workflow
- `Binary_Test_File.csv` - CSV artifact used in test/inference flow
- `merged_output.csv` - Intermediate merged dataset artifact
- `processed_flight_data_with_additional_features.csv` - Processed feature dataset
- `Kaggle_Submission_Regression_Test.csv` - Regression submission output
- `Kaggle_Submission_Binary_Classification_Test.csv` - Binary classification submission output
- `Kaggle_Submission_Multi_Class_Classification_Test.csv` - Multi-class submission output

## Tech Stack

- Python (Jupyter Notebook)
- `pandas`, `numpy`
- `scikit-learn`
- `scipy`
- `matplotlib`, `seaborn`
- `python-docx`

## Setup

1. Create/activate a Python environment (recommended).
2. Install dependencies:

```bash
python -m pip install jupyter pandas numpy scikit-learn scipy matplotlib seaborn python-docx
```

3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open and run:

- `i220540_AyyanAhmad.ipynb`

## Important Notes

- The notebook currently references several **absolute local paths** (for example, under `C:/Users/zayan/Downloads/...`).
- Update those paths to match your local dataset location before running.
- Some raw/intermediate datasets are expected outside this repository, so full reproducibility depends on access to the original dataset folders.

## Outputs

Running the notebook produces prediction outputs in CSV format, including Kaggle submission files for:

- Regression
- Binary classification
- Multi-class classification

## Suggested Improvements

- Replace hardcoded absolute paths with configurable relative paths
- Add a `requirements.txt` for environment reproducibility
- Split notebook logic into reusable `.py` modules for cleaner experimentation
- Add model persistence (`joblib`/`pickle`) and evaluation reports
