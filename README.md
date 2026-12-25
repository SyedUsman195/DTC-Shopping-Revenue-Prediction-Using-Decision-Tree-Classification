# DTC-Shopping-Revenue-Prediction-Using-Decision-Tree-Classification
MINI PROJECT



## 📌 Project Overview

This project focuses on predicting whether an online shopping visitor will generate revenue based on their browsing behavior and session information.

Using Machine Learning, specifically a **Decision Tree Classifier**, the model learns patterns from customer shopping sessions to classify whether a visitor is likely to make a purchase.

The project demonstrates an end-to-end Machine Learning workflow, including data preprocessing, categorical encoding, model training, prediction, and evaluation.

## 🎯 Objectives

- Analyze online shopping visitor behavior.
- Identify important factors influencing purchase decisions.
- Perform data preprocessing and feature engineering.
- Build a Decision Tree Classification model.
- Evaluate model performance using classification metrics.

## 📊 Dataset

The project uses an online shopping dataset containing visitor session information.

Features include:

- Administrative
- Administrative_Duration
- Informational
- Informational_Duration
- ProductRelated
- ProductRelated_Duration
- BounceRates
- ExitRates
- PageValues
- SpecialDay
- Month
- OperatingSystems
- Browser
- Region
- TrafficType
- VisitorType
- Weekend

**Target Variable:** `Revenue`

The target indicates whether a visitor generated revenue during their session.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Machine Learning Workflow

### 1. Data Loading
Loaded the dataset using Pandas and explored its structure.

### 2. Exploratory Data Analysis
Analyzed the dataset to understand feature distributions and relationships.

### 3. Data Preprocessing
- Separated independent and dependent variables.
- Encoded the target variable using LabelEncoder.
- Identified numerical and categorical features.
- Applied OneHotEncoder to categorical features.
- Used ColumnTransformer for preprocessing.

### 4. Train-Test Split

Split the dataset into training and testing sets:

- Training: 80%
- Testing: 20%

### 5. Model Building

Implemented a Decision Tree Classifier using Scikit-learn.

Initial model configuration:

- Algorithm: Decision Tree Classifier
- Criterion: Gini
- Maximum Depth: 5
- Random State: 42

### 6. Model Evaluation

Evaluated the model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 📁 Project Structure

```text
DTC-Shopping/
│
├── DTC_shopping.ipynb
├── online_shoppers_intention.csv
└── README.md
```

## 🚀 How to Run

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the project directory**

```bash
cd DTC-Shopping
```

**Step 3: Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `DTC_shopping.ipynb` and run the cells.

## 📈 Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Compare Decision Tree with Random Forest and Logistic Regression.
- Perform feature importance analysis.
- Improve model generalization and reduce overfitting.
- Deploy the model using Flask or Streamlit.

## 👨‍💻 Author

**Syed Usman**

Computer Science Engineering Student | Machine Learning Enthusiast

Interested in Artificial Intelligence, Machine Learning, and Data Science.

---

⭐ If you find this project interesting, consider giving the repository a star!
