# Transformer Fault Prediction using Decision Tree Algorithm

## 🔹 Project Overview

This project focuses on predicting faults in electrical transformers using Machine Learning techniques. Transformer failure can cause costly downtime and damage to connected systems, making fault prediction essential for preventive maintenance.
The goal of this project is to build a robust and accurate model that can detect and predict transformer faults before they occur, enabling smarter asset management and increased operational efficiency.

---

## 🔹 Problem Statement

Electrical transformers are critical assets in power systems, yet they are prone to faults due to aging, load fluctuations, and environmental conditions. Conventional fault detection methods are reactive and require manual inspection.
This project addresses the problem by applying **supervised learning techniques** to analyze operational data and classify the condition of transformers, allowing for **proactive fault prediction** and reducing unplanned outages.

---

## 🔹 Model Development

The model was developed using **Python** and **Scikit-learn** libraries, focusing on classification techniques.
After extensive testing with various algorithms (Random Forest, SVM, Logistic Regression), the **Decision Tree Classifier** demonstrated the best performance with a **99% AUC score**, ensuring high accuracy and interpretability.

### **Steps Involved**

1. **Data Collection & Preprocessing**

   - Cleaned and normalized transformer operational data.
   - Handled missing values and outliers for improved model stability.

2. **Exploratory Data Analysis (EDA)**

   - Analyzed parameter correlations and visualized data patterns.

3. **Model Training & Testing**

   - Trained a Decision Tree Classifier and validated performance with multiple metrics.

4. **Model Evaluation**

   - Achieved 99% AUC (Area Under Curve) using ROC analysis.
   - Conducted precision-recall and confusion matrix evaluation for validation.

5. **Deployment Readiness**

   - Prepared the model for integration into a simple front-end or monitoring dashboard.

---

## 🔹 Tools & Technologies

- **Programming Language:** Python
- **Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / Kaggle
- **Algorithm Used:** Decision Tree Classifier

---

## 🔹 User Interface Example

Below are example interface screens for displaying prediction results and system status.

| **Dashboard View**                         | **Fault Prediction Input Form**         | **Prediction Report View**                      |
| ------------------------------------------ | --------------------------------------- | ----------------------------------------------- |
| ![Dashboard Example](images/dashboard.png) | ![Input Example](images/input_form.png) | ![Report Example](images/prediction_report.png) |

---

## 🔹 Results & Evaluation

The Decision Tree model produced highly reliable predictions for transformer fault classification.

| **Model Accuracy**                           | **ROC Curve**                    |
| -------------------------------------------- | -------------------------------- |
| ![Accuracy Graph](images/accuracy_chart.png) | ![ROC Curve](images/Mathlab.png) |

**Highlights:**

- Achieved **99% AUC** on validation dataset.
- Clear class separation between normal and faulty states.
- High interpretability using tree visualization.

---

## 🔹 Future Enhancements

- Integrate with real-time transformer data through IoT sensors.
- Develop a complete web-based dashboard for live monitoring and visualization.
- Extend model capabilities using ensemble learning (e.g., XGBoost or Random Forest).

---

## 🔹 Author

**Ranjeet Choudhary**
[LinkedIn](https://www.linkedin.com/in/ranjeet-choudhary-39a684290) | [GitHub](https://github.com/Chran19)

---
