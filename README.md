# 💰 Insurance Price Prediction

A Machine Learning project that predicts individual medical insurance charges based on personal and lifestyle factors such as age, BMI, smoking habits, and region. This project demonstrates regression modeling, data analysis, and real-world cost prediction.

---

## 📌 Problem Statement

The objective is to build a regression model that can estimate medical insurance costs for individuals based on their demographic and health-related attributes.

This type of model can be useful for:

* Insurance companies for pricing policies
* Individuals to estimate expected insurance costs
* Risk assessment and financial planning

---

## 📂 Dataset

* Dataset: Medical Insurance Dataset
* Features include:

  * Age
  * Sex
  * BMI
  * Number of children
  * Smoker status
  * Region
  * Charges (target variable)

---

## ⚙️ Workflow

### 1. Data Preprocessing

* Handled categorical variables using encoding techniques
* Checked for missing values and data consistency
* Separated features (X) and target variable (y)
* Split dataset into training and testing sets

---

### 2. Feature Handling

* Managed both numerical and categorical features
* Applied scaling where required
* Prepared data for regression models

---

### 3. Model Training

Multiple regression models were trained and compared:

* Linear Regression
* K-Nearest Neighbors Regressor
* Decision Tree Regressor
* Other baseline regression models

---

### 4. Evaluation Metrics

Models were evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

These metrics help measure prediction accuracy and error magnitude.

---

## 📊 Results

The models were able to capture key relationships between lifestyle factors and insurance costs. Linear models provided strong baseline performance, while more complex models helped capture non-linear relationships.

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Jupyter Notebook

---

## 📁 Project Structure

```id="x2h7ps"
├── model.ipynb        # Data preprocessing, training, and evaluation
├── dataset.csv        # Insurance dataset
├── README.md          # Project documentation
```

---

## 🚀 Key Learnings

* Applying regression models to real-world financial data
* Handling categorical and numerical features together
* Understanding the impact of lifestyle factors on insurance costs
* Evaluating regression models using multiple metrics

---

## ⚠️ Limitations

* Limited feature engineering applied
* No hyperparameter tuning performed
* No cross-validation for robust evaluation

---

## 🔮 Future Improvements

* Add feature engineering (e.g., interaction between BMI and smoking)
* Perform hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
* Use cross-validation for better generalization
* Add feature importance and model interpretability
* Build a deployment interface (Streamlit / Web App)

---

## 🤝 Contributing

Feel free to fork this repository and improve the project!

---

## 📬 Contact

For feedback or suggestions, feel free to reach out.

---
