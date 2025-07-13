# Intro

- In 1943, Warren McCulloch and Walter Pitts introduced the **McCulloch-Pitts (MCP) neuron**, a binary logic gate that mimics brain cells [^1].
- In 1957, **Frank Rosenblatt** built on this to propose the **perceptron** — `a simple algorithm that could learn to classify inputs by adjusting weights` [^2].
- In 1960, **Bernard Widrow and Tedd Hoff** introduced **Adaline (Adaptive Linear Neuron)** — `an improved model that used continuous-valued activation for learning`.

➡️ Together, these models laid the foundation for modern neural networks and learning algorithms.

# The Perceptron Algorithm (Step-by-Step)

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

> perceptrons are updated based on unit step function

If the prediction is wrong (`ŷ ≠ y`), update the weights and bias:

- `error = y - ŷ`
- For each weight: `wⱼ ← wⱼ + η × error × xⱼ`
- Bias: `b ← b + η × error`

Where:

- `η` is the learning rate
- `xⱼ` is the j-th input feature
- `y` is the true label (0 or 1)

## 3. Perceptron convergence

> 💡 **Note**  
>  Rosenblatt proved mathematically that the perceptron learning rule converges if the two classes can be separated by a linear hyperplane. **However, if the classes cannot be separated perfectly by such a linear decision boundary, the weights will never stop updating unless we set a maximum number of epochs.**

# ⚙️ The Adaline Algorithm (Step-by-Step)

> Since Adaline uses a continuous output (not just binary), it's possible to get gradients of the error function, which allows us to update weights based on the whole dataset.

## 1. Prediction

For an input vector `x = [x₁, x₂, ..., xₙ]`, Adaline computes a weighted sum `z = w · x + b`

- Activation output: `ϕ(z) = z` (identity function)
- Final prediction: `ŷ = 1` if `z > 0`, otherwise `ŷ = 0`

**Where:**

- `w = [w₁, w₂, ..., wₙ]` is the **weight vector**
- `b` is the **bias**
- `·` is the **dot product**
- `ϕ(z)` is the **identity activation function** (i.e., no transformation is applied)

## 2. Update Rule (Using MSE and Gradient Descent)

> The objective function is often a loss or cost function that we want to minimize.

### 2.1 The loss function

Adaline minimizes the **Mean Squared Error (MSE)** between the activation output $\phi(z)$ and the target label $y$:

$\mathcal{L} = \frac{1}{2} \sum\_{i=1}^{n} (y^{(i)} - \phi(z^{(i)}))^2 $

Since $\phi(z) = z = \mathbf{w} \cdot \mathbf{x} + b$, we can compute the gradient of the loss with respect to the weights and bias:

- **For weights $w_j$:**
  $\frac{\partial \mathcal{L}}{\partial w\_j} = - (y - z) \cdot x\_j$

- **For bias $b$:** $\frac{\partial \mathcal{L}}{\partial b} = - (y - z)$

### 2.2 Update Rule

Using gradient descent to **minimize the loss**, we update in the direction of the negative gradient:

- Δw = -η _ ∂L/∂w = -η _ (y - z) · x
- Δb = -η _ ∂L/∂b = -η _ (y - z)

Where:

- `·`is the dot product
- `η` is the learning rate

---

### ✅ Summary:

- Adaline **computes the prediction `z`**, compares it to the true label `y`, and **updates the weights based on how far off `z` is**.
- The use of MSE gives us a **smooth loss surface**, allowing us to apply **gradient descent**.

> 💡 **Note:** This is what makes Adaline more powerful than the perceptron — it has a meaningful loss function and smoother learning dynamics.

## 🔍 Comparison: Perceptron vs. Adaline

| Feature                 | **Perceptron**                              | **Adaline**                                 |
| ----------------------- | ------------------------------------------- | ------------------------------------------- |
| **Error calculation**   | Instant update for misclassified data point | Error calculated over entire dataset        |
| **Weight update**       | After each data point                       | After averaging errors over all data points |
| **Activation function** | Step function (binary)                      | Linear function (continuous output)         |
| **Update method**       | One-by-one (stochastic)                     | Batch (Gradient Descent)                    |

# 📚 References

[^1]: McCulloch, W. S., & Pitts, W. (1943). _A Logical Calculus of the Ideas Immanent in Nervous Activity_. Bulletin of Mathematical Biophysics, 5(4), 115–133.
[^2]: Rosenblatt, F. (1957). _The Perceptron: A Perceiving and Recognizing Automaton_. Cornell Aeronautical Laboratory.
