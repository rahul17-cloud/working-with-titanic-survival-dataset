# Titanic Survival Prediction

A machine learning project that predicts whether a passenger would have survived the Titanic disaster based on their characteristics.

## Project Overview

This project uses a Random Forest Classifier to predict survival outcomes from the famous Titanic dataset. The model analyzes passenger features like age, class, gender, and fare to make predictions about survival probability.

## Dataset

- **File:** `tested.csv`
- **Features:** 
  - PassengerId: Unique identifier (removed before modeling)
  - Pclass: Passenger class (1st, 2nd, or 3rd)
  - Sex: Passenger gender
  - Age: Passenger age in years
  - SibSp: Number of siblings/spouses aboard
  - Parch: Number of parents/children aboard
  - Fare: Ticket fare paid
  - Embarked: Port of embarkation (C, Q, or S)
  - Cabin: Cabin number (removed due to many missing values)
- **Target Variable:** Survived (0 = No, 1 = Yes)

## Project Files

- **Titanic_Survival_Prediction.ipynb** - Main Jupyter notebook containing all analysis and modeling steps
- **tested.csv** - Dataset containing passenger information and survival outcomes
- **README.md** - This file

## Methodology

### 1. Data Loading & Exploration
- Load the Titanic dataset from CSV
- Initial data inspection

### 2. Data Preprocessing
- **Dropped columns:** PassengerId, Name, Ticket (not useful for prediction)
- **Dropped column:** Cabin (too many missing values)
- **Missing value handling:**
  - Age: Filled with median value
  - Embarked: Filled with most common port
- **Feature encoding:**
  - Sex: Label encoded (male=1, female=0)
  - Embarked: One-hot encoded with drop_first=True to avoid multicollinearity
- **Feature scaling:** StandardScaler applied to Age and Fare columns

### 3. Model Training
- **Algorithm:** Random Forest Classifier
- **Train-Test Split:** 80-20 split with random_state=42
- **Model Configuration:** Default parameters with random_state=42 for reproducibility

### 4. Model Evaluation
- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Classification Report

## Requirements

```
pandas
numpy
scikit-learn
```

## Installation

1. Clone or download this repository
2. Install required packages:
   ```bash
   pip install pandas numpy scikit-learn
   ```

## Usage

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook Titanic_Survival_Prediction.ipynb
   ```

2. Run all cells in sequence to:
   - Load and explore the data
   - Perform preprocessing
   - Train the model
   - View evaluation metrics

## Results

The notebook outputs comprehensive evaluation metrics including:
- Classification Report with precision, recall, and F1-scores
- Overall Accuracy
- Precision (of positive predictions)
- Recall (sensitivity)
- F1 Score

## Key Insights

- The model uses 10 features after preprocessing and encoding
- Random Forest handles non-linear relationships well
- Features are normalized to ensure equal importance in the model
- The 80-20 train-test split ensures robust evaluation

## Future Improvements

- Hyperparameter tuning for the Random Forest model
- Trying alternative algorithms (SVM, Gradient Boosting, Neural Networks)
- Feature engineering to create new meaningful variables
- Cross-validation for more robust evaluation
- Feature importance analysis

## Author

Titanic Survival Prediction Project

## License

This project uses the famous Titanic dataset which is publicly available.
