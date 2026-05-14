# 🧠 Handwritten Digit Recognition using CNN  
👩‍💻 Name: Mai Ragab  

---

## 📌 Problem Description  
This project implements a Convolutional Neural Network (CNN) for handwritten digit recognition using the MNIST dataset.  
The model classifies grayscale images of handwritten digits (0–9) 📊.

---

## 📂 Dataset  
The MNIST dataset contains **28×28 grayscale images** of handwritten digits ✍️.  
It is loaded using `torchvision.datasets.MNIST`.

---

## ⚙️ Data Preprocessing  
The following preprocessing steps were applied:

- 🔄 Conversion of images to tensors  
- 📏 Normalization (mean = 0.5, std = 0.5)  
- ✂️ Train/Validation split (80% / 20%)  

---

## 🧱 Model Architecture  

Two CNN models were implemented with the same architecture but different optimizers:

### 🧠 CNN Architecture
- Conv2D (32 filters)  
- ReLU Activation ⚡  
- Batch Normalization  
- Max Pooling  
- Conv2D (64 filters)  
- ReLU Activation ⚡  
- Batch Normalization  
- Max Pooling  
- Fully Connected Layer (128 neurons)  
- Dropout (0.5)  
- Output Layer (10 classes 🔢)  

---

## 🚀 Optimizers Used  

### 🔵 Model 1: CNN + Adam  
- Optimizer: Adam  
- Learning Rate: 0.001  

### 🟢 Model 2: CNN + SGD  
- Optimizer: SGD  
- Learning Rate: 0.01  

---

## 🏋️ Training Details  
- Loss Function: CrossEntropyLoss  
- Epochs: 10 🔁  
- Batch Size: 64 📦  
- Metrics: Loss & Accuracy (Train / Validation)  

---

## 📊 Evaluation Results  

| Model        | Accuracy | Loss      |
|-------------|----------|-----------|
| 🤖 CNN + Adam | 99.19%   | 0.033103  |
| 🤖 CNN + SGD  | 99.15%   | 0.025986  |

---

## 📈 Visualization  
The following plots were used to analyze performance:

- 📉 Training vs Validation Loss  
- 📈 Training vs Validation Accuracy  
- 🎯 Dual-axis Matplotlib plots  

---

## ✨ Key Features  
- 🧠 CNN-based image classification  
- 🧪 Batch Normalization for stability  
- 🧯 Dropout for regularization  
- ⚖️ Comparison between Adam vs SGD  
- 📊 Performance tracking during training  

---

## ▶️ How to Run  

```bash
pip install torch torchvision matplotlib
