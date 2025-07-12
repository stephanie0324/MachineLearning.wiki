
# 🧠 The Birth of Machine Learning

- In 1943, Warren McCulloch and Walter Pitts introduced the **McCulloch-Pitts (MCP) neuron**, a binary logic gate that mimics brain cells [^1].  
- In 1957, **Frank Rosenblatt** built on this to propose the **perceptron** — `a simple algorithm that could learn to classify inputs by adjusting weights` [^2].  
- In 1960, **Bernard Widrow and Tedd Hoff** introduced **Adaline (Adaptive Linear Neuron)** — `an improved model that used continuous-valued activation for learning`.  

➡️ Together, these models laid the foundation for modern neural networks and learning algorithms.

---

# 🔁 The Perceptron Algorithm (Step-by-Step)

## 1. Prediction

For an input vector `x = [x₁, x₂, ..., xₙ]`, the perceptron computes a weighted sum:

- `z = w · x + b`  
- Output `ŷ = 1` if `z > 0`, otherwise `ŷ = 0`

Where:
- `w = [w₁, w₂, ..., wₙ]` is the weight vector  
- `b` is the bias  
- `·` is the dot product

---

## 2. Update Rule

If the prediction is wrong (`ŷ ≠ y`), update the weights and bias:

- `error = y - ŷ`
- For each weight: `wⱼ ← wⱼ + η × error × xⱼ`
- Bias: `b ← b + η × error`

Where:
- `η` is the learning rate  
- `xⱼ` is the j-th input feature  
- `y` is the true label (0 or 1)

---

## ✅ Intuition

- If the prediction is correct → no change.  
- If it's wrong → adjust weights to reduce future error.  
- This gradually moves the decision boundary to correctly separate the classes.

> 🟡 **Highlight:** It is important to note that the convergence of the perceptron is only guaranteed if the two classes are linearly separable, which mean that two classes can be perfectly separated by a linear decision boundary.

---

# ⚙️ The Adaline Algorithm (Step-by-Step)

## 1. Prediction

For an input vector `x = [x₁, x₂, ..., xₙ]`, Adaline computes a weighted sum:

- `z = w · x + b`  
-  Before training output: `z`
-  After training output `ŷ = 1` if `z > 0`, otherwise `ŷ = 0`

Where:  
- `w = [w₁, w₂, ..., wₙ]` is the weight vector  
- `b` is the bias  
- `·` is the dot product

---

## 2. Update Rule

Unlike the perceptron, Adaline updates weights based on the **linear activation output** instead of the binary prediction:

- `error = y - ϕ(z)`  
- For each weight: `wⱼ ← wⱼ + η × error × xⱼ`  
- Bias: `b ← b + η × error`

Where:  
- `η` is the learning rate  
- `xⱼ` is the j-th input feature  
- `y` is the true label (0 or 1)  
- \( ϕ(z) \) is the activation output (equal to \( z \))
---

## 🔍 Comparison: Perceptron vs. Adaline

| Aspect               | Perceptron                         | Adaline                               |
|----------------------|----------------------------------|-------------------------------------|
| Activation function  | Unit step (binary)                | Identity (linear)                    |
| Weight update based on| Binary prediction error           | Continuous activation error          |
| Learning stability   | Less stable, discrete updates     | More stable, gradient-based updates  |


# 📚 References

[^1]: McCulloch, W. S., & Pitts, W. (1943). *A Logical Calculus of the Ideas Immanent in Nervous Activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133.  
[^2]: Rosenblatt, F. (1957). *The Perceptron: A Perceiving and Recognizing Automaton*. Cornell Aeronautical Laboratory.
