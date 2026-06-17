# 🍎 Python AI Project: Artificial Intelligence and Predictions

### Case: Score Customer's credit

Machine Learning model to automatically predict the credit score of a bank's customers, classifying them into three categories: **Poor**, **Standard**, and **Good**.

## 📋 Description

Based on a database of 100,000 customer records and 25 columns (age, occupation, annual salary, number of loans, days overdue, credit history, among others), the project trains and compares classification models to determine the credit score of new customers.

## 🛠️ Tech

- Python 3.11
- pandas
- scikit-learn

## 📂 Structure

- `inicial.ipynb` — notebook start
- `MLprediction.ipynb` — complete pipeline of trainning, eval and prediction
- `clientes.csv` — data set to trainning
- `novos_clientes.csv` — customers to prediction

## 🔄 Steps

1. **Understanding the challenge** — defining customer credit scores.
2. **Importing the database** using pandas.
3. **Preparing the data** — encoding text columns (profession, credit mix, and payment behavior) with `LabelEncoder`.
4. **Training the AI** — separating data into training/test sets (70/30) and training two models: `RandomForestClassifier` and `KNeighborsClassifier`.
5. **Choosing the best model** — comparing accuracy.
6. **Predicting new customers** with the chosen model.

## 📊 Output

| Model | accuracy |
|--------|----------|
| Random Forest | ~0.83 |
| KNN | ~0.74 |

The **Random Forest** showed the best performance and was chosen to predict new customers.

## ▶️ How to run

```bash
pip install pandas scikit-learn

```

Open `MLprediction.ipynb` in a Jupyter environment and run the cells in order.

---

**Author:** I 🍎 evamitlazarin
**Date:** January 10, 2026
