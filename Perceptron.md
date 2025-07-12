
# 🧠 The Birth of Machine Learning

In 1943, Warren McCulloch and Walter Pitts introduced the **McCulloch-Pitts (MCP) neuron**, a binary logic gate that mimics brain cells [^1].  
In 1957, **Frank Rosenblatt** built on this to propose the **perceptron** — a simple algorithm that could learn to classify inputs by adjusting weights [^2]. This laid the foundation for modern neural networks.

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

---

## 🧠 Summary Table

| Component    | Description                                   |
|--------------|-----------------------------------------------|
| `x`          | Input features                                |
| `w`          | Weights vector                                |
| `b`          | Bias term                                     |
| `ŷ`          | Prediction: `1 if w · x + b > 0`, else `0`     |
| Update       | If wrong: adjust `w` and `b` using error       |
| Converges    | If data is linearly separable                 |

---

# 📚 References

[^1]: McCulloch, W. S., & Pitts, W. (1943). *A Logical Calculus of the Ideas Immanent in Nervous Activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133.  
[^2]: Rosenblatt, F. (1957). *The Perceptron: A Perceiving and Recognizing Automaton*. Cornell Aeronautical Laboratory.
