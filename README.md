# Prediction of Adult Income based on Census Data

Predicts whether an individual's income exceeds $50K/year using the UCI Census Income dataset. Includes data preprocessing, model training, and a Tkinter desktop GUI for predictions.

## Dataset

- **File:** `adult.csv`
- **Rows:** 32,561
- **Target:** `income` — `<=50K` or `>50K`
- **Features:** age, workclass, education, occupation, marital status, relationship, race, sex, hours per week, native country

## Models and Accuracy

| Model | Accuracy |
|---|---|
| Random Forest | 83.83% |
| Gradient Boosting (XGBoost) | 83.81% |
| CART | 83.17% |
| SVM | 83.02% |
| Decision Tree | 82.44% |

Best model: **Random Forest**

## Requirements

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
Pillow
joblib
```

Install with:

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn Pillow joblib
```

## How to Run

**1. Train the model — run all cells in:**
```
myNotebook.ipynb
```

**2. Launch the GUI — run the last cell in the notebook.**  
Fill in the form fields and click **Predict**.

## Files

| File | Description |
|---|---|
| `adult.csv` | Raw census dataset |
| `myNotebook.ipynb` | Full ML pipeline and GUI code |
| `image.png` | Background image for the GUI |
| `Project_Report.pdf` | Academic report for this project |
