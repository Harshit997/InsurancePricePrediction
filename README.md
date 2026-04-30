# 💰 Insurance Price Prediction

A Machine Learning regression project that predicts medical insurance charges based on demographic and health-related factors. The project includes data visualization, preprocessing, and model training using Linear Regression.

---

## 📌 Problem Statement

The objective is to build a regression model that estimates insurance charges (`charges`) based on:

* age
* sex
* BMI
* number of children
* smoker status
* region

---

## 📂 Dataset

* Dataset: Medical Insurance Dataset
* Target variable: `charges`

### Features:

* age
* sex
* bmi
* children
* smoker
* region

---

## 🔍 Exploratory Data Analysis (EDA)

Performed visual analysis to understand relationships between features and insurance charges:

* Distribution of charges using histogram
* Count plots for:

  * sex
  * smoker
  * region
* Scatter plots:

  * age vs charges
  * BMI vs charges
* Box plots:

  * smoker vs charges
  * region vs charges

These visualizations helped identify patterns such as higher charges for smokers and increasing cost trends with age.

---

## ⚙️ Data Preprocessing

### 1. Feature Separation

* `X` → input features
* `y` → target (`charges`)

---

### 2. Encoding

* Applied **One-Hot Encoding** using `pd.get_dummies()`
* Categorical features encoded:

  * sex
  * smoker
  * region

---

### 3. Train-Test Split

* 80% training
* 20% testing
* `random_state = 42`

---

### 4. Feature Scaling

* Applied `StandardScaler` on numerical features:

  * age
  * bmi
  * children

---

## 🤖 Model Training

### Model Used:

* Linear Regression

The model was trained on scaled data and used to predict insurance charges.

---

## 📊 Model Evaluation

### Metrics Used:

* R² Score

The model performance was evaluated based on how well it explains the variance in insurance charges.

---

## 📈 Results

* The model captures key relationships between features and insurance costs
* Smoking status and age show strong influence on predicted charges

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## 📁 Project Structure

```id="kq7r9m"
model.ipynb      # EDA, preprocessing, and model training
README.md        # Documentation
```

---

## 🚀 Key Learnings

* Understanding the impact of lifestyle factors on insurance pricing
* Applying one-hot encoding for categorical features
* Using linear regression for cost prediction
* Performing EDA to extract meaningful insights

---

## ⚠️ Limitations

* Only linear regression model used
* Limited evaluation metrics (only R²)
* No cross-validation or hyperparameter tuning

---

## 🔮 Future Improvements

* Add additional evaluation metrics (MAE, RMSE)
* Try advanced regression models (Random Forest, Gradient Boosting)
* Perform feature engineering
* Use cross-validation for better generalization

---
