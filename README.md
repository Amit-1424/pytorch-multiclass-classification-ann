# Multiclass Classification using ANN (PyTorch)

## Project Overview

This project implements a multiclass classification Artificial Neural Network (ANN) using PyTorch.

The model classifies input samples into one of 7 different classes using a fully connected neural network.

The workflow includes:

* Data preprocessing
* Label encoding
* Feature scaling
* Tensor conversion
* Mini-batch training
* Model checkpoint saving
* Accuracy evaluation

---

## Technologies Used

* Python
* PyTorch
* NumPy
* Pandas
* Scikit-learn

---

## Workflow

1. Load dataset
2. Separate features and labels
3. Encode categorical target labels
4. Split data into train and test sets
5. Standardize features
6. Convert data into tensors
7. Create TensorDataset and DataLoader
8. Build ANN model
9. Train using CrossEntropyLoss and Adam optimizer
10. Save best model
11. Evaluate classification accuracy

---

## ANN Architecture

Input Layer → 64 Neurons → ReLU
Hidden Layer → 64 Neurons → ReLU
Output Layer → 7 Neurons

---

## Loss Function and Optimizer

* Loss Function: CrossEntropyLoss
* Optimizer: Adam

---

## Features Implemented

* Multiclass classification
* Label encoding
* Feature normalization
* Mini-batch gradient descent
* Deep neural network training
* Best model checkpoint saving
* Accuracy evaluation

---

## Model Evaluation

The model predicts one of 7 output classes and evaluates performance using classification accuracy.

---

## Future Improvements

* Add dropout layers
* Add validation loop
* Plot training and validation loss curves
* Use confusion matrix
* Add precision, recall, and F1-score
* Hyperparameter tuning

---

## How to Run

Install dependencies:

```bash id="ixk0wf"
pip install -r requirements.txt
```

Run the Python file or notebook.

---

## Dataset

Dataset used for multiclass classification with 7 target classes.

---
