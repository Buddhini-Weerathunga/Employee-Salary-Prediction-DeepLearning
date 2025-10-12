### 📘 **Description**

This script builds and evaluates an **LSTM-based deep learning model** for **credit card fraud detection** using transaction sequence data. It captures **temporal spending patterns** to identify anomalies that indicate fraudulent activity.

---

### 🧠 **Key Features**

* **Preprocessing:**
  Loads the Kaggle *Credit Card Fraud Detection* dataset, scales numeric features, encodes categorical data, and creates sequential samples for LSTM input.

* **Model Architecture:**
  **LSTM(64)** → **Dropout(0.3)** → **BatchNormalization** → **Dense(32, ReLU)** → **Dropout(0.3)** → **Dense(1, Sigmoid)**
  *(Optimizer: Adam, Loss: Binary Crossentropy)*

* **Training:**
  Includes **EarlyStopping**, **ReduceLROnPlateau**, and **ModelCheckpoint** callbacks.
  Uses **class weighting** to handle imbalanced data.

* **Evaluation:**
  Reports **Accuracy**, **Precision**, **Recall**, **AUC score**, **Confusion Matrix**, and plots **training curves** and **ROC curve**.

* **Outputs:**

  * Saves best model as `best_lstm_model.h5`
  * Saves plots: `lstm_training_history.png`, `lstm_roc_curve.png`

---

### ⚙️ **Pipeline Summary**

1. Load and preprocess data (`creditcard.csv`)
2. Create transaction sequences
3. Split into train/validation/test sets
4. Train LSTM model
5. Evaluate and visualize results

---

In short:

> **This script implements a complete, end-to-end LSTM-based credit card fraud detection system — from preprocessing to model training, evaluation, and visualization — optimized for handling imbalanced datasets.**
