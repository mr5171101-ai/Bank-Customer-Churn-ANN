# Bank Customer Churn Prediction using ANN

This repository contains an Artificial Neural Network (ANN) implementation to predict bank customer churn (Binary Classification).

## Dataset Info
* **Source:** Bank Customer Churn Prediction.csv
* **Target Variable:** `churn` (1 = Churned, 0 = Retained)

## Preprocessing Steps
1. Removed unique identifiers (`customer_id`).
2. Checked for missing values.
3. One-Hot Encoded categorical variables (`country`, `gender`).
4. Applied `StandardScaler` to numerical features for optimal neural network convergence.

## ANN Architecture
* **Input Layer:** Matches processed feature dimensions.
* **Hidden Layer 1:** 64 units, ReLU activation, 20% Dropout.
* **Hidden Layer 2:** 32 units, ReLU activation, 20% Dropout.
* **Output Layer:** 1 unit, Sigmoid activation (Binary Classification).

## Compilation & Training
* **Optimizer:** Adam
* **Loss Function:** Binary Crossentropy
* **Epochs:** 30
* **Batch Size:** 32