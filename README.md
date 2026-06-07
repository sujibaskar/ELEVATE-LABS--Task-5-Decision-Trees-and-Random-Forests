#  Task 4: Classification with Logistic Regression

##  Objective

The objective of this task is to build a binary classification model using logistic regression. The model predicts the probability of a data point belonging to a particular class.

---

## Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

##  Dataset

The Breast Cancer Wisconsin dataset was used for this task. It is a binary classification dataset used to predict whether a tumor is malignant or benign.

---

## Steps Performed

### 1. Data Loading

* Loaded dataset using sklearn
* Converted into DataFrame format

---

### 2. Data Preprocessing

* Split data into training and testing sets
* Standardized features using StandardScaler

---

### 3. Model Training

* Used Logistic Regression from sklearn
* Trained model on training data

---

### 4. Model Evaluation

* Evaluated using confusion matrix
* Calculated precision, recall, and F1-score
* Computed ROC-AUC score

---

### 5. Visualization

* Plotted ROC curve to evaluate performance

---

### 6. Understanding Sigmoid Function

* Used sigmoid function to convert outputs into probabilities

---

## Key Learnings

* Logistic regression is used for classification problems
* Feature scaling improves model performance
* Evaluation metrics provide deeper insights than accuracy
* ROC curve helps understand model performance across thresholds

