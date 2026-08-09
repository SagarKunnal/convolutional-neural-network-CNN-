# 🧠 Handwritten Digit Recognition: Perceptron vs. ANN vs. CNN

A comprehensive deep learning study comparing **Single Layer Perceptron**, **Artificial Neural Networks (ANN)**, and **Convolutional Neural Networks (CNN)** for handwritten digit classification on the **MNIST dataset** using **TensorFlow / Keras**.

---

## 📂 Repository Structure

```text
.
├── CNN.ipynb          # Jupyter Notebook containing preprocessing, model training, & comparative evaluation
└── README.md          # Project documentation
```

---

## 🏗️ Model Architectures Compared

| Architecture | Input Shape | Key Layers | Optimizer | Output Activation |
| :--- | :--- | :--- | :--- | :--- |
| **Perceptron** | `(28, 28)` | `Flatten` ➔ `Dense(10)` | `SGD` | `Softmax` |
| **ANN (MLP)** | `(28, 28)` | `Flatten` ➔ `Dense(128, ReLU)` ➔ `Dense(64, ReLU)` ➔ `Dense(10)` | `Adam` | `Softmax` |
| **CNN** | `(28, 28, 1)` | `Conv2D(32)` ➔ `MaxPool` ➔ `Conv2D(64)` ➔ `MaxPool` ➔ `Flatten` ➔ `Dense(128, ReLU)` ➔ `Dropout(0.5)` ➔ `Dense(10)` | `Adam` | `Softmax` |

---

## 🔑 Key Features & Workflow

1. **Data Preprocessing & Normalization:**
   - Pixel values normalized from `[0, 255]` to `[0.0, 1.0]`.
   - Labels converted to One-Hot Encoded format (`to_categorical`).
   - Images reshaped for 1D input (Perceptron/ANN) and 2D spatial channel input `(28, 28, 1)` (CNN).

2. **Comparative Training & Evaluation:**
   - Epoch-by-epoch tracking of training and validation accuracy/loss.
   - Side-by-side accuracy curve comparison across all three models.
   - Visual prediction comparison showing model outputs on individual test images.

3. **Performance Diagnostics:**
   - **Confusion Matrix Heatmap** evaluating CNN classification performance across all 10 digit classes.
   - **Final Accuracy Bar Chart** highlighting the spatial feature extraction superiority of CNN.

---

## ⚙️ Prerequisites & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SagarKunnal/convolutional-neural-network-CNN-.git
   cd convolutional-neural-network-CNN-
   ```

2. **Install required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
   ```

3. **Run the Notebook:**
   ```bash
   jupyter notebook CNN.ipynb
   ```

---

## 🛠️ Built With

* [Python 3.x](https://www.python.org/)
* [TensorFlow / Keras](https://www.tensorflow.org/)
* [Scikit-Learn](https://scikit-learn.org/)
* [Pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/)
* [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/)
