# Symptom-Based Disease Prediction & Health Recommendation System

A machine learning web application that predicts a possible disease from user-provided symptoms and provides associated informational resources such as precautions, medications, diet recommendations, and workout suggestions.

> **Disclaimer:** This is an educational machine learning project and is not a medical diagnostic tool. Predictions and recommendations should not be treated as professional medical advice.

---

## Overview

This project demonstrates an end-to-end machine learning workflow:

```text
User Symptoms
      │
      ▼
Symptom Encoding
      │
      ▼
SVC Classification Model
      │
      ▼
Predicted Disease
      │
      ├── Disease Description
      ├── Precautions
      ├── Medication Information
      ├── Diet Recommendation
      └── Workout Recommendation
```

The trained Support Vector Classifier is integrated into a Flask web application that allows users to enter multiple symptoms and receive the model's predicted disease along with related informational content.

---

## Problem Statement

Given a set of symptoms provided by a user, the system predicts a disease category using a supervised machine learning classification model.

The input symptoms are represented as a binary feature vector:

```text
Symptom Present     → 1
Symptom Absent      → 0
```

The resulting feature vector is passed to the trained SVC model.

---

## Machine Learning Workflow

### 1. Data Preparation

The project uses a symptom-disease training dataset containing symptom features and corresponding disease labels.

Supporting datasets provide:

* Disease descriptions
* Precautions
* Medication information
* Diet recommendations
* Workout recommendations
* Symptom severity information

---

### 2. Train/Test Split

The dataset is divided into training and testing subsets:

```python
train_test_split(
    X,
    Y,
    test_size=0.3,
    random_state=20
)
```

The model is trained on the training data and evaluated on the test data.

---

### 3. Model Comparison

Multiple classification algorithms were explored:

* Support Vector Classifier
* Random Forest
* Gradient Boosting
* K-Nearest Neighbors
* Multinomial Naive Bayes

The project ultimately uses a **linear Support Vector Classifier (SVC)** for the deployed application.

```python
SVC(kernel='linear')
```

---

## Symptom Encoding

The application maintains a symptom-to-index mapping.

For example:

```text
itching        → 0
skin_rash      → 1
joint_pain     → 6
headache       → 31
cough          → 24
```

When a user enters symptoms, a binary feature vector is generated.

Example:

```text
Input:
headache, cough, fatigue

Encoded vector:
[0, 0, ..., 1, ..., 1, ..., 1, ...]
```

The vector is then passed to the trained SVC model.

---

## Prediction

The trained model predicts a disease class:

```python
svc.predict(input_vector)
```

The predicted class is mapped to its corresponding disease name.

The application then retrieves supporting information for that disease from the associated datasets.

---

## Recommendation Layer

After prediction, the application retrieves:

### Disease Description

A description associated with the predicted disease.

### Precautions

General precautionary information associated with the disease.

### Medication Information

Medication-related information stored in the dataset.

### Diet

Dietary recommendations associated with the predicted disease.

### Workout

Exercise/workout information associated with the predicted disease.

These outputs are **dataset-based informational recommendations**, not clinically generated prescriptions.

---

## Web Application

The application is built using Flask.

### User Flow

```text
User opens application
        │
        ▼
Enters symptoms
        │
        ▼
Flask receives request
        │
        ▼
Symptoms converted to feature vector
        │
        ▼
SVC Model
        │
        ▼
Disease Prediction
        │
        ▼
Supporting datasets queried
        │
        ▼
Results rendered in HTML
```

---

## Project Structure

```text
symptom-disease-prediction/
│
├── app.py
│
├── datasets/
│   ├── Training.csv
│   ├── Symptom-severity.csv
│   ├── symtoms_df.csv
│   ├── description.csv
│   ├── precautions_df.csv
│   ├── medications.csv
│   ├── diets.csv
│   └── workout_df.csv
│
├── models/
│   └── svc.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   └── img.png
│
├── medicine.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Tech Stack

**Programming Language**

* Python

**Machine Learning**

* Scikit-learn
* Support Vector Machine

**Data Processing**

* Pandas
* NumPy

**Model Persistence**

* Pickle

**Backend**

* Flask

**Frontend**

* HTML
* CSS

---

## Installation

### 1. Clone the repository

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open the local Flask application in your browser.

---

## Example Input

```text
itching, skin_rash, nodal_skin_eruptions
```

The system converts the symptoms into the corresponding feature vector and passes it to the trained SVC model.

The application then displays the predicted disease and associated informational content.

---

## Key Features

* Multi-symptom input
* Binary symptom encoding
* Supervised disease classification
* Linear SVC model
* Model serialization using Pickle
* Flask backend
* HTML frontend
* Disease information lookup
* Precaution information
* Medication information
* Diet recommendations
* Workout recommendations

---

## Skills Demonstrated

This project demonstrates practical understanding of:

* Machine Learning Classification
* Support Vector Machines
* Feature Engineering
* Feature Encoding
* Train/Test Splitting
* Model Comparison
* Model Persistence
* Pandas Data Processing
* Flask Application Development
* ML Model Integration
* End-to-End ML Application Development

---


The predicted disease, medications, precautions, diet suggestions, and workout information are generated from the project's dataset and should **not** be considered a medical diagnosis, prescription, or substitute for consultation with a qualified healthcare professional.
