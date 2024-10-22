# Leveraging MLflow for Experiment Tracking in Bioinformatics

<br>
<br>
<p align="center">
    <img src="https://github.com/ua-datalab/Bioinformatics/blob/main/images/mlflow.png" width="650">
</p>
<br>
<br>

Image credits: [mlflow.org](https://mlflow.org/docs/latest/index.html)

---

> [!IMPORTANT]
> :clock1: **Schedule**
> - 3:00pm-3:10pm: Welcome and introduction to MLflow
> - 3:10pm-3:20pm: The importance of experiment tracking in bioinformatics
> - 3:20pm-3:50pm: Hands-on session with MLflow in Jupyter Notebook
> - 3:50pm-4:00pm: Resources and closing remarks

> [!IMPORTANT]
> :heavy_exclamation_mark: **Requirements**
> - Basic knowledge of Python and machine learning concepts
> - Familiarity with Jupyter Notebook
> - Access to **Google Colab**, **CyVerse**, or your **local machine**
> - **GitHub** account (optional for accessing the notebook)
> - **Anaconda** or **Python 3.8+** installed (if using a local machine)

> [!IMPORTANT]
> :white_check_mark: **Expected Outcomes**
> - Understand the role of MLflow in managing machine learning experiments
> - Learn how to set up MLflow for experiment tracking
> - Gain hands-on experience logging parameters, metrics, and artifacts
> - Apply MLflow to a bioinformatics machine learning task
> - Explore ways to improve reproducibility and collaboration in research projects

<br>

---

## Table of Contents

- [Topic Overview](#topic-overview)
- [Getting Started](#getting-started)
  - [Option 1: Google Colab](#option-1-google-colab)
  - [Option 2: CyVerse](#option-2-cyverse)
  - [Option 3: Local Machine](#option-3-local-machine)
- [Hands-On Session: Experiment Tracking with MLflow](#hands-on-session-experiment-tracking-with-mlflow)
  - [Overview](#overview)
  - [Dataset](#dataset)
  - [Steps](#steps)
    - [1. Import Libraries](#1-import-libraries)
    - [2. Load and Explore the Dataset](#2-load-and-explore-the-dataset)
    - [3. Data Preprocessing](#3-data-preprocessing)
    - [4. Split Data into Training and Testing Sets](#4-split-data-into-training-and-testing-sets)
    - [5. Set Up MLflow Experiment](#5-set-up-mlflow-experiment)
    - [6. Define and Run Experiments](#6-define-and-run-experiments)
    - [7. Viewing Experiment Results](#7-viewing-experiment-results)
    - [8. Visualize Performance](#8-visualize-performance)
    - [9. Load the Best Model](#9-load-the-best-model)
- [Closing Remarks and Resources](#closing-remarks-and-resources)
  - [Additional Resources](#additional-resources)
- [Next Steps](#next-steps)
- [Notebook Access](#notebook-access)

---

## Topic Overview

This workshop introduces **MLflow**, an open-source platform designed to streamline the machine learning lifecycle. Participants will learn how MLflow can enhance reproducibility and collaboration in bioinformatics by tracking experiments, packaging code, and sharing models.

## What is MLflow?

**MLflow** is an open-source platform for managing the end-to-end machine learning lifecycle. It tackles four primary functions:

1. **Experiment Tracking**: Recording and querying experiments, code, data, and results.
2. **Model Packaging**: Packaging ML code in a reusable, reproducible form in order to share with other data scientists or transfer to production.
3. **Model Management**: Centralized management and deployment of models from a variety of ML libraries.
4. **Model Registry**: A collaborative hub to share and manage ML models.

### Why MLflow in Bioinformatics?

- **Reproducibility**: Bioinformatics experiments often involve complex pipelines and large datasets. MLflow helps in tracking parameters, versions, and outputs, ensuring experiments can be replicated.
- **Collaboration**: Facilitates sharing of results and models among team members.
- **Scalability**: Manages multiple experiments efficiently, allowing researchers to focus on analysis rather than logistics.
- **Integration**: Works well with popular ML libraries and can be integrated into existing bioinformatics workflows.

### Key Components of MLflow

1. **MLflow Tracking**: API and UI for logging parameters, code versions, metrics, and output files.
2. **MLflow Projects**: Standard format for packaging reusable data science code.
3. **MLflow Models**: A standard format for packaging machine learning models that can be used in various downstream tools.
4. **Model Registry**: Store, annotate, discover, and manage models in a central repository.

---

## Getting Started

To participate in the hands-on session, please access the Jupyter Notebook provided:

- **GitHub Repository**: [MLflow_Bioinformatics_Workshop.ipynb](https://github.com/ua-datalab/Bioinformatics/blob/main/Workshops/MLflow/MLflow_Bioinformatics_Workshop.ipynb)


### Setup Environment

Ensure you have all the required libraries installed: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, and `mlflow`.

#### Option 1: Google Colab

- **Open the notebook directly in Google Colab**:

  [Open in Colab](https://colab.research.google.com/)

- Ensure you have a Google account to access Colab.

- **Install MLflow** by running the following cell at the beginning of your notebook:

  ```python
  !pip install mlflow==2.6.0
  ```

#### Option 2: CyVerse

- **Log in to your CyVerse account.**

- **Launch the JupyterLab application** from the CyVerse Discovery Environment.

- **Upload the notebook file** `MLflow_Bioinformatics_Workshop.ipynb` to your workspace.

- **Open the notebook** in JupyterLab.

- **Install MLflow** by running the following cell at the beginning of your notebook:

  ```python
  !pip install mlflow==2.6.0
  ```

#### Option 3: Local Machine with Visual Studio Code (Using Anaconda)

If you prefer to run the notebook on your local machine using Visual Studio Code and Anaconda:

1. **Install Visual Studio Code**:

   - Download and install VS Code from the [official website](https://code.visualstudio.com/).

2. **Install the Python Extension**:

   - Open VS Code.
   - Go to the Extensions view by clicking on the Extensions icon on the Activity Bar on the side of VS Code or pressing `Ctrl+Shift+X` (`Cmd+Shift+X` on macOS).
   - Search for **"Python"** and install the extension published by Microsoft.

3. **Install the Jupyter Extension**:

   - In the Extensions view, search for **"Jupyter"** and install the extension published by Microsoft.

4. **Install Anaconda Distribution** (if not already installed):

   - Download and install Anaconda from the [official website](https://www.anaconda.com/products/distribution) (Python 3.8 or higher is recommended).

5. **Create a Conda Environment**:

   - Open **Anaconda Prompt** (Windows) or **Terminal** (macOS/Linux).

   - **Create a new Conda environment** named `mlflow_env`:

     ```bash
     conda create -n mlflow_env python=3.8
     ```

   - **Activate the environment**:

     - On Windows:

       ```bash
       conda activate mlflow_env
       ```

     - On macOS/Linux:

       ```bash
       source activate mlflow_env
       ```

6. **Install the Required Libraries in the Conda Environment**:

   - **Install libraries via Conda**:

     ```bash
     conda install pandas numpy scikit-learn matplotlib
     ```

   - **Install MLflow** (since it's not available via Conda, use pip within the Conda environment):

     ```bash
     pip install mlflow==2.6.0
     ```

7. **Open the Notebook in VS Code**:

   - **Open VS Code**.
   - **Open the folder** containing your notebook file (`MLflow_Bioinformatics_Workshop.ipynb`):
     - Go to `File` > `Open Folder` and select the folder where your notebook is saved.
   - In the Explorer view (usually on the left side), click on the notebook file to open it.

8. **Select the Conda Environment in VS Code**:

   - In VS Code, select the Python interpreter associated with your Conda environment:

     - Press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS) to open the Command Palette.
     - Type `Python: Select Interpreter` and select it.
     - Choose the interpreter that corresponds to your `mlflow_env` Conda environment. It should display something like `Python 3.8.10 ('mlflow_env': conda)`.

9. **Select the Kernel**:

   - At the top right of the notebook editor, you should see the kernel information.
   - Ensure that the kernel selected is the one from your Conda environment where you installed the libraries.
   - Click on the kernel name to change or verify the kernel.

10. **Verify the Installation**:

    - To confirm that all libraries are installed correctly, run the following import statements at the beginning of your notebook:

      ```python
      import mlflow
      import pandas as pd
      import numpy as np
      import sklearn
      import matplotlib
      ```

    - If no errors occur, you're all set!

---

Now you're ready to proceed with the workshop notebook using Visual Studio Code and Anaconda on your local machine!

*Note: Always ensure that your Conda environment is activated when working on your project to avoid any package conflicts.*

---

## Hands-On Session: Experiment Tracking with MLflow

### Overview

In this session, we'll:

- Use a bioinformatics dataset to build a machine learning model.
- Implement MLflow to track experiments.
- Analyze results to identify the best-performing model.

### Dataset

We'll work with the **Pima Indians Diabetes Dataset**, which contains medical data for predicting diabetes onset. Although not a genomic dataset, it serves as a suitable example for understanding MLflow in a bioinformatics context.

### Steps

#### 1. Import Libraries

```python
import mlflow
import mlflow.sklearn
import pandas as pd
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, roc_auc_score
```

#### 2. Load and Explore the Dataset

```python
# Load dataset
data = pd.read_csv('https://raw.githubusercontent.com/ua-datalab/Bioinformatics/main/Datasets/pima-indians-diabetes.csv')

# Display first few rows
data.head()
```

#### 3. Data Preprocessing

```python
# Check for missing values
data.isnull().sum()

# Split features and target
X = data.drop('Outcome', axis=1)
y = data['Outcome']
```

#### 4. Split Data into Training and Testing Sets

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 5. Set Up MLflow Experiment

```python
mlflow.set_experiment("Bioinformatics_Diabetes_Prediction")
```

#### 6. Define and Run Experiments

We'll test different hyperparameters for the Random Forest model.

```python
n_estimators_list = [50, 100, 150]
max_depth_list = [5, 10, 15]

for n_estimators in n_estimators_list:
    for max_depth in max_depth_list:
        with mlflow.start_run():
            # Model training
            rf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=42)
            rf.fit(X_train, y_train)

            # Predictions
            y_pred = rf.predict(X_test)
            y_proba = rf.predict_proba(X_test)[:, 1]
            auc_score = roc_auc_score(y_test, y_proba)

            # Log parameters and metrics
            mlflow.log_param("n_estimators", n_estimators)
            mlflow.log_param("max_depth", max_depth)
            mlflow.log_metric("roc_auc", auc_score)

            # Log model
            mlflow.sklearn.log_model(rf, "random_forest_model")

            print(f"Run with n_estimators={n_estimators}, max_depth={max_depth}, AUC={auc_score:.4f}")
```

#### 7. Viewing Experiment Results

Since we're in a notebook environment, we can use MLflow's tracking API to retrieve and display results.

```python
from mlflow.tracking import MlflowClient

client = MlflowClient()
experiment = client.get_experiment_by_name("Bioinformatics_Diabetes_Prediction")
runs = client.search_runs(experiment_ids=experiment.experiment_id)

# Create a DataFrame of runs
runs_df = pd.DataFrame([
    {
        'run_id': run.info.run_id,
        'n_estimators': int(run.data.params['n_estimators']),
        'max_depth': int(run.data.params['max_depth']),
        'roc_auc': float(run.data.metrics['roc_auc']),
    } for run in runs
])

# Display the runs sorted by AUC score
runs_df.sort_values(by='roc_auc', ascending=False, inplace=True)
runs_df.reset_index(drop=True, inplace=True)
runs_df
```

#### 8. Visualize Performance

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10,6))
sns.lineplot(data=runs_df, x='n_estimators', y='roc_auc', hue='max_depth', marker='o')
plt.title('Model Performance by Hyperparameters')
plt.xlabel('Number of Estimators')
plt.ylabel('ROC AUC Score')
plt.legend(title='Max Depth')
plt.show()
```

#### 9. Load the Best Model

```python
# Get the best run
best_run_id = runs_df.iloc[0]['run_id']

# Load the model from the best run
best_model = mlflow.sklearn.load_model(f"runs:/{best_run_id}/random_forest_model")

# Evaluate the model
y_pred_best = best_model.predict(X_test)
print(classification_report(y_test, y_pred_best))
```

---

## Closing Remarks and Resources

MLflow simplifies the management of machine learning experiments, making it easier to track progress, reproduce results, and collaborate with others. In bioinformatics, where reproducibility is crucial, tools like MLflow can significantly enhance research quality.

### Additional Resources

- **MLflow Documentation**: [https://mlflow.org/docs/latest/index.html](https://mlflow.org/docs/latest/index.html)
- **MLflow GitHub Repository**: [https://github.com/mlflow/mlflow](https://github.com/mlflow/mlflow)
- **CyVerse Learning Materials**: [https://learning.cyverse.org/](https://learning.cyverse.org/)
- **Bioinformatics Data Sources**: [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/), [Ensembl](https://ensembl.org/)

---

## Next Steps

- **Experiment Further**: Try different models like Support Vector Machines or Neural Networks.
- **Extend the Workflow**: Incorporate data preprocessing steps and feature engineering into MLflow tracking.
- **Collaborate**: Use MLflow's model registry to share models with your team.

---

## Notebook Access

- **GitHub Repository**: [https://github.com/ua-datalab/Bioinformatics/tree/main/Workshops/MLflow](https://github.com/ua-datalab/Bioinformatics/tree/main/Workshops/MLflow)
- **Direct Notebook Link**: [MLflow_Bioinformatics_Workshop.ipynb](https://github.com/ua-datalab/Bioinformatics/blob/main/Workshops/MLflow/MLflow_Bioinformatics_Workshop.ipynb)

---


## Common Issues and Troubleshooting

- **Environment Conflicts**: Ensure that MLflow and other libraries are installed in the correct environment.
- **File Permissions**: Check for read/write permissions when logging artifacts.
- **Version Mismatch**: Use the latest version of MLflow compatible with your environment.

---

<p align="center">
    <img src="https://www.clipartmax.com/png/full/140-1401444_data-science-transparent-icon-data-science-icon-png.png" width="100">
</p>

---

**Thank you for participating!** Feel free to reach out with any questions or feedback.