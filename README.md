# 🧠 Custom 3-Layer Neural Network (No PyTorch / TensorFlow)
This project demonstrates how to **build and train a simple neural network from scratch** using **pure Python and math** (no deep learning frameworks).
It’s a great hands-on exercise to understand how neural networks actually work behind the scenes: from forward propagation to backpropagation and gradient descent.
---

## 🚀 Project Overview

This repository implements a **3-layer fully connected feed-forward neural network** capable of learning from numerical data through **manual weight updates** using gradient descent.

The goal is to show how deep learning fundamentals  like activation functions, loss calculation, and backpropagation  can be implemented **using only NumPy and mathematical logic**.

### 🧩 Architecture

- **Input Layer** – Takes feature inputs  
- **Hidden Layers (2)** – Apply weighted transformations and nonlinear activation (Sigmoid / ReLU)  
- **Output Layer** – Produces final predictions (e.g., for regression or classification)

---

## ⚙️ Features

✅ Forward Propagation (matrix multiplication + activation functions)  
✅ Backpropagation (manual gradient computation)  
✅ Weight and bias updates using Gradient Descent  
✅ Support for common activation functions (Sigmoid, ReLU, etc.)  
✅ Mean Squared Error (MSE) / Cross Entropy Loss  
✅ Easily extendable to more layers or neurons  

---

## 📚 Insights

- How data flows through a neural network  
- How activations and losses are computed  
- How gradients are derived and applied to weights  
- How deep learning libraries like PyTorch/TensorFlow work internally  

---

## 🧮 Core Mathematics

The project implements all steps manually using math:

**Forward Pass:**
\[
Z = W \cdot X + b
\]
\[
A = f(Z)
\]

**Backward Pass:**
\[
dW = \frac{dL}{dZ} \cdot X^T
\]
\[
db = \sum \frac{dL}{dZ}
\]

**Parameter Update:**
\[
W = W - \alpha \cdot dW
\]
\[
b = b - \alpha \cdot db
\]

---

## 🧰 Tech Stack

- **Language:** Python 3  
- **Libraries:** NumPy (for linear algebra operations)  
- **No deep learning frameworks used (e.g., PyTorch, TensorFlow)**  

---
