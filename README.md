# Machine Learning Algorithms – Titanic Classification

This repository contains hands-on Machine Learning practice using the **Titanic dataset**.

## Algorithms Covered

- Random Forest Classifier
- XGBoost Classifier

## Project Structure

```text
ml-algorithms-titanic/
│
├── Random_Forest_Classifier.ipynb
├── XGBoost_Classifier.ipynb
├── data/
│   └── titanic.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Workflow Used

1. Load the Titanic dataset
2. Remove unnecessary columns
3. Handle missing values
4. Separate features (`X`) and target (`y`)
5. Split data into training and testing sets
6. Encode categorical columns using `OneHotEncoder`
7. Build a preprocessing + model `Pipeline`
8. Train the classifier
9. Make predictions
10. Evaluate using `classification_report`
11. For XGBoost, use `GridSearchCV` for hyperparameter tuning

## Dataset

The Titanic dataset is included in:

```text
data/titanic.csv
```

The notebooks are configured to load it using:

```python
pd.read_csv("data/titanic.csv")
```

## Installation

```bash
pip install -r requirements.txt
```

## Run

Open the notebooks in Jupyter Notebook, JupyterLab, or VS Code.

## Skills Demonstrated

- Pandas
- Train/Test Split
- Missing Value Handling
- One-Hot Encoding
- ColumnTransformer
- Pipeline
- Random Forest
- XGBoost
- Hyperparameter Tuning
- GridSearchCV
- Classification Report
- Precision, Recall and F1-score

## Author

Manjunath Y P
