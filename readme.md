# AI Based Network Intrusion Detection System Using Machine Learning

## 📌 Project Overview
This project is a desktop application developed using Python and Tkinter that detects network intrusions using Machine Learning algorithms. It analyzes network traffic data from the NSL-KDD dataset and classifies whether the traffic is normal or an attack.

The system uses:

- Support Vector Machine (SVM)
- Artificial Neural Network (ANN)

to detect intrusion patterns and evaluate their performance.

---

## 🎯 Features

- Upload NSL-KDD Dataset
- Preprocess Dataset
- Train Machine Learning Models
- Run SVM Algorithm
- Run ANN Algorithm
- Detect Network Attacks from Test Data
- Display Accuracy Results
- Visualize Accuracy Graph
- GUI Interface using Tkinter

---

## 🧠 Algorithms Used

### 1. Support Vector Machine (SVM)
- Kernel: RBF
- Feature Selection: Chi-Square
- Used for classification of network traffic

### 2. Artificial Neural Network (ANN)
- Input Layer: 25 neurons
- Hidden Layers: 30 and 25 neurons
- Output Layer: 1 neuron
- Activation: ReLU, Sigmoid
- Optimizer: Adam

---

## 🖥️ Technologies Used

- Python
- Tkinter (GUI)
- Pandas
- NumPy
- Scikit-learn
- Keras
- Matplotlib

---

## 📂 Dataset

Dataset used: **NSL-KDD Dataset**

It contains network traffic features and labels indicating:

- Normal Traffic
- Attack Traffic

---

## ⚙️ Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/network-intrusion-detection.git
cd network-intrusion-detection
