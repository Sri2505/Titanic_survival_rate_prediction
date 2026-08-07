# 🚢 Titanic Survival Prediction using Machine Learning

## 📌 Project Overview

This project predicts whether a passenger survived the Titanic disaster using Machine Learning techniques. It demonstrates a complete machine learning pipeline, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and performance evaluation.

The model is built using a **Support Vector Machine (SVM)** classifier and optimized using **GridSearchCV** to improve prediction performance.

---

## 🎯 Objectives

- Analyze the Titanic passenger dataset
- Explore relationships between passenger attributes and survival
- Handle missing values and prepare the dataset
- Train a Support Vector Machine (SVM) classifier
- Optimize the model using GridSearchCV
- Evaluate model performance using classification metrics

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Dataset

The project uses the famous **Titanic Dataset**, which contains passenger information such as:

- Passenger ID
- Passenger Class (Pclass)
- Name
- Sex
- Age
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Ticket Number
- Fare
- Cabin
- Embarked Port
- Survival Status (Target Variable)

Target Variable:

- **0 → Did Not Survive**
- **1 → Survived**

---

## 📊 Project Workflow

### 1. Data Loading

- Load the Titanic dataset using Pandas.
- Inspect the dataset structure and summary statistics.

### 2. Exploratory Data Analysis (EDA)

- Display dataset information
- Check missing values
- View descriptive statistics
- Analyze class distribution
- Visualize important relationships using plots

### 3. Data Preprocessing

- Handle missing values
- Encode categorical variables
- Select relevant features
- Split data into training and testing sets
- Standardize numerical features using **StandardScaler**

### 4. Model Training

Train a **Support Vector Machine (SVM)** classifier on the processed dataset.

### 5. Hyperparameter Tuning

Optimize the SVM model using **GridSearchCV** by searching for the best values of:

- C
- Gamma

### 6. Model Evaluation

Evaluate the trained model using:

- Confusion Matrix
- Classification Report
- Accuracy Score

---

## 🤖 Machine Learning Algorithm

### Support Vector Machine (SVM)

Support Vector Machine is a supervised learning algorithm used for classification tasks. It identifies the optimal decision boundary (hyperplane) that best separates different classes while maximizing the margin between them.

---

## 📈 Evaluation Metrics

The model performance is assessed using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📁 Project Structure

```
Titanic-Survival-Prediction/
│
├── train.csv
├── titanic.ipynb
├── README.md
└── requirements.txt
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Titanic-Survival-Prediction.git
```

Navigate to the project directory

```bash
cd Titanic-Survival-Prediction
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
titanic.ipynb
```

Run all cells sequentially.

---

## 📚 Libraries Required

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 📌 Future Improvements

- Compare multiple machine learning algorithms (Random Forest, Logistic Regression, XGBoost, etc.)
- Perform advanced feature engineering
- Improve feature selection
- Deploy the model as a web application using Flask or Streamlit
- Add interactive dashboards for data visualization

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Submit a Pull Request.

---

## 📄 License

This project is intended for educational and learning purposes.

---


