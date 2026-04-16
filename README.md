This project is a clean, "from-scratch" implementation of a single-layer neural network (a Perceptron) using only NumPy. It demonstrates the fundamental mechanics of backpropagation and gradient descent.

Here is a professional `README.md` template you can use for your GitHub repository.

---

# Simple Perceptron from Scratch

A minimalist implementation of a single-layer neural network (Perceptron) built in Python using **NumPy**. This project demonstrates the core mathematical principles of machine learning, including forward propagation, error calculation, and weight optimization via backpropagation.

## 🚀 Overview

The network is trained to solve a basic binary classification problem. It learns to map a 3-element input vector to a specific output based on patterns in the training data.

### Key Features
* **Zero High-Level Frameworks**: No TensorFlow or PyTorch. Just pure linear algebra with NumPy.
* **Sigmoid Activation**: Implements the Sigmoid function and its derivative for non-linear mapping.
* **Backpropagation**: Manual implementation of gradient calculation and weight updates.

## 🧠 How it Works

The model follows these mathematical steps:

1.  **Initialization**: Weights are initialized using a normal distribution.
2.  **Forward Pass**: Calculates the dot product of inputs and weights, then applies the Sigmoid activation function:
    $$f(x) = \frac{1}{1 + e^{-x}}$$
3.  **Error Calculation**: Determines the difference between the predicted output and the actual target.
4.  **Backpropagation**: Adjusts weights by calculating the "delta" (error weighted by the gradient of the sigmoid curve).

## 🛠️ Installation & Usage

### Prerequisites
Ensure you have Python installed, along with the following libraries:
```bash
pip install numpy matplotlib pandas
```

### Running the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open the `.ipynb` file in Google Colab or Jupyter Notebook.
3. Run the cells to see the model train over 1,000 epochs.

## 📊 Results

After 1,000 iterations, the model converges to near-perfect predictions. 

**Training Example Data:**
| Input | Target Output | Model Prediction (Post-Training) |
| :--- | :--- | :--- |
| `[0, 0, 1]` | `0` | `~0.007` |
| `[0, 1, 1]` | `0` | `~0.004` |
| `[1, 0, 1]` | `1` | `~0.996` |
| `[1, 1, 1]` | `1` | `~0.994` |

## 📂 Project Structure
* `perceptron.ipynb`: The main notebook containing the implementation and training logic.
* `README.md`: Project documentation.

---

### Future Improvements
* Add hidden layers to solve non-linearly separable problems (like XOR).
* Implement different activation functions (ReLU, Tanh).
* Add visualization for the error loss over time.
