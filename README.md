- CVI620 – Assignment 2 (Q2)
MNIST Digit Classification from CSV

This project implements multiple machine learning models to classify handwritten digits (0–9) using the MNIST dataset provided in CSV format. 
Each image is represented as a flattened vector of 784 pixel values. The goal was to compare different algorithms and achieve at least 90% accuracy, as required by the 
assignment.

- Dataset Description

The file mnist_train.csv contains:

60,000 samples

1 label column — digit (0–9)

784 pixel columns — flattened 28×28 grayscale image

Before training, all pixel values were normalized to the range 0–1.

- Models Implemented
1. Neural Network (MLP) – Best Model

Dense(256) → Dropout

Dense(128) → Dropout

Output: Dense(10, Softmax)

Optimizer: Adam

Epochs: 10

Accuracy: 97.83%

2. Support Vector Machine (SVM)

Linear kernel

Trained on 10,000 samples for efficiency

Accuracy: 91.38%

3. Random Forest Classifier

200 trees

Trained on 10,000 samples

Accuracy: 94.85%

- Results Summary
Model	Accuracy
MLP (Neural Network)	97.83%
Random Forest	94.85%
SVM (Linear)	91.38%

All models achieved the required 90%+ accuracy, and the MLP clearly performed the best on the MNIST dataset.

- How to Run the Notebook

Open the notebook:
CVI620_Assignment2_Q2_MNIST.ipynb

Upload the provided MNIST CSV file when prompted:

mnist_train.csv


Run all cells to:

Load and preprocess data

Train all three models

Evaluate and compare results

