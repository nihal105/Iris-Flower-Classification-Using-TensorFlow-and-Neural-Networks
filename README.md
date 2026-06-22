# Iris Flower Species Classification using Artificial Neural Networks (ANN)

> Deep Learning Project for Predicting Iris Flower Species using TensorFlow/Keras with Model Persistence and Feature Scaling.

---

##  Overview

This project demonstrates the implementation of an **Artificial Neural Network (ANN)** to classify Iris flower species based on flower measurements. The model is trained using the famous Iris dataset and achieves highly accurate predictions across three species.

The project follows a complete machine learning workflow including data preprocessing, feature scaling, model training, evaluation, and model serialization for future deployment.

---

##  Problem Statement

Given the following flower measurements:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

Predict the flower species:

* Iris Setosa
* Iris Versicolor
* Iris Virginica

---

##  Project Highlights

✔ Data Preprocessing & Feature Engineering

✔ Feature Scaling using StandardScaler

✔ Deep Learning Model using TensorFlow/Keras

✔ Multi-Class Classification

✔ Model Evaluation using Accuracy, Classification Report & Confusion Matrix

✔ Saved ANN Model (.keras)

✔ Saved Scaler (.pkl) for Deployment

✔ End-to-End Machine Learning Pipeline

---

##  Technologies Used

| Technology         | Purpose                         |
| ------------------ | ------------------------------- |
| Python             | Programming Language            |
| TensorFlow / Keras | Deep Learning                   |
| Scikit-Learn       | Data Preprocessing & Evaluation |
| Pandas             | Data Manipulation               |
| NumPy              | Numerical Computing             |
| Matplotlib         | Data Visualization              |
| Seaborn            | Statistical Visualization       |
| Joblib             | Model Serialization             |

---

## 📂 Project Structure

```bash
├── iris ANN deep learning.ipynb
├── iris_ann_model.keras
├── iris_scaler.pkl
└── README.md
```

---

##  Dataset Information

The Iris dataset contains 150 flower samples distributed across three species.

| Feature      | Description         |
| ------------ | ------------------- |
| Sepal Length | Length of the sepal |
| Sepal Width  | Width of the sepal  |
| Petal Length | Length of the petal |
| Petal Width  | Width of the petal  |

### Target Classes

* Setosa
* Versicolor
* Virginica

---

##  Machine Learning Workflow

```text
Data Collection
        ↓
Data Preprocessing
        ↓
Feature Scaling
        ↓
Label Encoding
        ↓
Train-Test Split
        ↓
ANN Model Development
        ↓
Model Training
        ↓
Performance Evaluation
        ↓
Model Saving
```

---

##  ANN Architecture

Input Layer → Hidden Layer → Hidden Layer → Output Layer

### Activation Functions

* ReLU (Hidden Layers)
* Softmax (Output Layer)

### Optimizer

```python
Adam
```

### Loss Function

```python
Categorical Crossentropy
```

### Metric

```python
Accuracy
```

---

##  Model Evaluation

The model performance is evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

### Metrics Used

```python
accuracy_score()
classification_report()
confusion_matrix()
```

---

##  Saved Models

### Trained ANN Model

```text
iris_ann_model.keras
```

### Feature Scaler

```text
iris_scaler.pkl
```

These files can be directly used for future predictions without retraining the model.

---

##  Sample Prediction

```python
sample = [[5.1, 3.5, 1.4, 0.2]]

sample_scaled = scaler.transform(sample)

prediction = model.predict(sample_scaled)

predicted_class = prediction.argmax()

print(predicted_class)
```

---

##  Key Learnings

* Data Preprocessing
* Feature Scaling
* Deep Learning Fundamentals
* Multi-Class Classification
* TensorFlow/Keras Model Building
* Model Serialization & Reusability

---

##  Future Enhancements

* Streamlit Web Application
* Hyperparameter Tuning
* Cross Validation
* Cloud Deployment
* Explainable AI (SHAP)

---

##  Author

### Muhammed Nihal

Aspiring Data Analyst & AI Enthusiast

🔹 Python
🔹 SQL
🔹 Power BI
🔹 Machine Learning
🔹 Deep Learning

GitHub: https://github.com/nihal105

---


