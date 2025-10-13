## 🧠 Deep Neural Network (DNN) for Credit Card Fraud Detection

---

### 📘 Project Overview  
This notebook implements a **Deep Neural Network (DNN)** as a baseline classifier for **credit card fraud detection**.  
The DNN serves as a benchmark to compare against more advanced models like **LSTM**, **CNN**, and **Autoencoder**.

---

### 🎯 Why DNN as Baseline?  
✅ **Simple Architecture:** Dense layers with dropout and batch normalization  
✅ **Fast Training:** Quick to train and evaluate  
✅ **Good Performance:** Reliable baseline performance for comparison  
✅ **Interpretable:** Easy to understand and debug  

---

### 🏗️ Model Architecture  

**Structure:**  
Input Layer → Dense(128) → BatchNorm → Dropout →  
Dense(64) → BatchNorm → Dropout →  
Dense(32) → BatchNorm → Dropout →  
Dense(1, sigmoid)

**Optimizer:** Adam  
**Loss Function:** Binary Crossentropy with class weights  
**Regularization:** Dropout + Batch Normalization  

---

### 🔑 Key Features  

- **Class Imbalance Handling:** Weighted loss function  
- **Regularization:** Prevents overfitting with dropout  
- **Early Stopping:** Automatic training termination  
- **Comprehensive Evaluation:** Multiple metrics and visualizations  

---
