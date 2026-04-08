# Neural-Network-For-Handwritten-Digits
# 🧠 Handwritten Digit Classification using Neural Networks

This repository demonstrates the power of **Deep Learning** in Computer Vision. Using the **MNIST dataset**, I built and trained an Artificial Neural Network (ANN) capable of recognizing handwritten digits (0-9) with over 98% accuracy.

---

## 🛠️ The Deep Learning Stack
* **Framework:** TensorFlow & Keras
* **Language:** Python
* **Libraries:** NumPy (Matrix operations), Matplotlib (Visualization), Seaborn (Heatmaps)
* **Dataset:** MNIST (60,000 training images, 10,000 test images)

---

## 🏗️ Neural Network Architecture

The model is built using a **Sequential** API with the following layers:

1.  **Flatten Layer:** Converts the $28 \times 28$ pixel 2D image into a 1D array of 784 pixels.
2.  **Dense Hidden Layer:** 100 neurons with **ReLU** (Rectified Linear Unit) activation to learn complex patterns.
3.  **Output Layer:** 10 neurons (one for each digit 0-9) with **Sigmoid** activation to output probability scores.



---

## 🧪 Project Workflow

### 1. Data Normalization
* Scaled the pixel values (0-255) down to a range of **0 to 1** by dividing by 255. This step is crucial for faster convergence and better performance of the neural network.

### 2. Model Training
* **Optimizer:** Used the **Adam** optimizer for efficient weight updates.
* **Loss Function:** Implemented `sparse_categorical_crossentropy` as the labels are integers.
* **Epochs:** Trained for 5 iterations to reach high precision without overfitting.

### 3. Evaluation & Visualization
* **Confusion Matrix:** Plotted a heatmap using Seaborn to identify which digits were occasionally confused (e.g., mistaking a 2 for an 8).
* **Prediction Testing:** Visualized individual test images alongside the model's predicted label to verify performance.

---

## 📈 Results
* **Training Accuracy:** ~98.4%
* **Loss:** ~0.05
The model successfully classifies handwritten digits with near-human accuracy, proving the effectiveness of simple dense networks for standard image recognition tasks.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)

2. **Install Dependencies:**
pip install tensorflow numpy matplotlib seaborn

3. **Execute:** Open NeuralNetworkForHandwritten.ipynb in Jupyter or VS Code and run all cells.
