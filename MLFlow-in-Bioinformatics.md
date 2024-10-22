## Data Visualization using R

<p align="center"> <img src="https://github.com/ua-datalab/Bioinformatics/blob/main/images/mlflow.png?raw=true" width=640></p>

***

<em>Image credit: <a href="https://mlflow.org/docs/latest/index.html">mlflow.org</a></em>
---

>[!important]
> :clock1: **Schedule** (October 29, 3:00pm - 4:00pm)
> - **3:00pm-3:12pm**: Welcome and Introduction to MLflow (What is MLflow?)
> - **3:12pm-3:25pm**: Key Features and Best Practices (Why use MLflow in Bioinformatics?)
> - **3:25pm-4:00pm**: Hands-on Session with MLflow in Jupyter Notebook (Experiment Tracking and Model Management)

---

>[!important]
> :heavy_exclamation_mark: **Requirements**
> - Basic knowledge of Python and machine learning concepts
> - MLflow installed on your local machine, or access to an environment where you can use MLflow, such as [Google Colab](https://colab.research.google.com/) or [CyVerse](https://cyverse.org/)
>    - If using Colab, you'll need a Google account
>    - If using CyVerse, you'll need a registered CyVerse account (Register for a CyVerse account)
> - Familiarity with Jupyter Notebooks

---

>[!important]
> :white_check_mark: **Expected Outcomes**
> - Understanding of MLflow and its importance in the machine learning lifecycle
> - Hands-on experience with tracking experiments using MLflow
> - Ability to log parameters, metrics, and models in MLflow
> - Knowledge of how to apply MLflow to bioinformatics research for improved reproducibility and collaboration

<br>


# MLflow for Bioinformatics

Welcome to the MLflow Workshop! In this session, we'll explore how MLflow can enhance your bioinformatics research by tracking experiments, managing models, and improving reproducibility. We'll work through a Jupyter Notebook that demonstrates these concepts using a real-world bioinformatics dataset.

## Table of Contents
1. [Introduction](#introduction)
2. [Setup](#setup)
3. [Data Loading and Preprocessing](#data-loading-and-preprocessing)
4. [Model Training and Evaluation](#model-training-and-evaluation)
5. [Experiment Tracking with MLflow](#experiment-tracking-with-mlflow)
6. [Visualizing and Comparing Experiments](#visualizing-and-comparing-experiments)
7. [Conclusion and Next Steps](#conclusion-and-next-steps)

---

## Introduction

**MLflow** is an open-source platform designed to manage the machine learning lifecycle. It offers tools for experiment tracking, reproducibility, and deployment, which are crucial in bioinformatics research where experiments can become complex and datasets large.

**Key Features:**
- **Tracking**: Log parameters, code versions, metrics, and output files when running machine learning code.
- **Projects**: Package data science code in a format to reproduce runs on any platform.
- **Models**: Manage and deploy models from various ML libraries.
- **Model Registry**: Centralized repository to collaboratively manage the full lifecycle of ML models.

---

## Setup

Let's begin by setting up our environment.

```python
# Install the latest version of MLflow
!pip install mlflow==2.6.0

# Import necessary libraries
import mlflow
import mlflow.sklearn
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, roc_auc_score, roc_curve
import matplotlib.pyplot as plt
%matplotlib inline
```

---

## Data Loading and Preprocessing

We'll use the **Breast Cancer Wisconsin** dataset, a popular bioinformatics dataset for classification tasks.

```python
# Load the dataset
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer()

# Create a DataFrame
df = pd.DataFrame(data.data, columns=data.feature_names)
df['target'] = data.target

# Preview the data
df.head()
```

**Data Preprocessing**

```python
# Separate features and target
X = df.drop('target', axis=1)
y = df['target']

# Split into training and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, stratify=y, test_size=0.2, random_state=42)

# Feature scaling
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```

---

## Model Training and Evaluation

We'll train a **Random Forest Classifier** to predict tumor malignancy.

```python
# Define model parameters
n_estimators = 100
max_depth = 5
random_state = 42

# Initialize the model
model = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=random_state)

# Train the model
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)[:, 1]

# Evaluate the model
accuracy = accuracy_score(y_test, y_pred)
roc_auc = roc_auc_score(y_test, y_pred_proba)

print(f"Accuracy: {accuracy:.4f}")
print(f"ROC AUC Score: {roc_auc:.4f}")
```

---

## Experiment Tracking with MLflow

Now, we'll use MLflow to log our experiment's parameters, metrics, and model artifacts.

```python
# Start an MLflow run
with mlflow.start_run():
    # Log parameters
    mlflow.log_param("n_estimators", n_estimators)
    mlflow.log_param("max_depth", max_depth)
    mlflow.log_param("random_state", random_state)
    
    # Log metrics
    mlflow.log_metric("accuracy", accuracy)
    mlflow.log_metric("roc_auc", roc_auc)
    
    # Log the model
    mlflow.sklearn.log_model(model, "random_forest_model")
    
    # Plot and log the ROC curve
    fpr, tpr, thresholds = roc_curve(y_test, y_pred_proba)
    plt.figure(figsize=(8,6))
    plt.plot(fpr, tpr, label=f"ROC Curve (AUC = {roc_auc:.2f})")
    plt.plot([0, 1], [0, 1], 'k--', label="Random Classifier")
    plt.xlabel("False Positive Rate")
    plt.ylabel("True Positive Rate")
    plt.title("Receiver Operating Characteristic")
    plt.legend(loc="lower right")
    plt.savefig("roc_curve.png")
    mlflow.log_artifact("roc_curve.png")
    plt.show()
```

---

## Visualizing and Comparing Experiments

Since we're not running a local MLflow server, we'll programmatically retrieve and display the logged experiments.

```python
# Set the tracking URI to the local file system
mlflow.set_tracking_uri("file:///content/mlruns")

# Get the experiment details
experiment = mlflow.get_experiment_by_name("Default")
experiment_id = experiment.experiment_id

# Fetch all runs from the experiment
runs = mlflow.search_runs(experiment_ids=experiment_id)

# Display the runs
runs[["run_id", "metrics.accuracy", "metrics.roc_auc", "params.n_estimators", "params.max_depth"]]
```

**Comparing Multiple Runs**

Try changing the model parameters and re-running the experiment logging cell to see how different parameters affect performance.

---

## Conclusion and Next Steps

In this workshop, we've:

- **Explored** how to set up and use MLflow in a Jupyter Notebook.
- **Implemented** a Random Forest Classifier on a bioinformatics dataset.
- **Logged** parameters, metrics, and artifacts using MLflow.
- **Retrieved and compared** experiment runs to analyze model performance.

**Next Steps:**

- **Experiment:** Modify parameters like `n_estimators` and `max_depth` to see their impact.
- **Extend:** Use different models or datasets relevant to your research.
- **Integrate:** Apply MLflow to your existing projects for better experiment management.
- **Explore:** Dive into advanced MLflow features like the Model Registry and MLflow Projects.

---

**Additional Resources:**

- **MLflow Documentation:** [https://mlflow.org/docs/latest/index.html](https://mlflow.org/docs/latest/index.html)
- **Breast Cancer Dataset Info:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic))