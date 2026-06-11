# Breast Cancer Prediction

This project predicts whether a breast mass is `malignant` or `benign` using machine learning on cell nucleus features extracted from digitized fine needle aspirate (FNA) images.

## Project Files

- `Breast Cancer Prediction.ipynb` - main notebook with preprocessing, EDA, model training, and evaluation
- `Breast Cancer Prediction.pdf` - PDF export of the notebook
- `data.csv` - dataset used for training and testing

## Workflow

The notebook follows this flow:

1. Load the dataset with `pandas`
2. Drop unused columns: `id` and `Unnamed: 32`
3. Check missing values, data types, and summary statistics
4. Explore the data using a diagnosis count plot and a correlation heatmap
5. Split the data into training and testing sets with a `70/30` split
6. Train two classification models:
   - `DecisionTreeClassifier`
   - `LogisticRegression`
7. Compare model performance on the test set

## Results

Reported notebook accuracy on the test split:

- Decision Tree Classifier: `93.57%`
- Logistic Regression: `97.08%`

The notebook concludes that Logistic Regression performs better than the Decision Tree model for this split of the dataset.

## Requirements

Install the main dependencies with:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## How To Run

Open the notebook from this folder:

```bash
jupyter notebook "Breast Cancer Prediction.ipynb"
```

## Possible Improvements

- Scale features before Logistic Regression to avoid convergence warnings
- Add confusion matrix, precision, recall, and F1-score
- Use cross-validation for a more reliable comparison
- Tune model hyperparameters
