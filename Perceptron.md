
# The Birth of Machine Learning

- The idea of artificial neurons dates back to 1943, when Warren McCulloch and Walter Pitts proposed the first simplified model of a brain cell — the **McCulloch-Pitts (MCP) neuron** — representing it as a binary logic gate [^1].  
- Building on this concept, **Frank Rosenblatt** introduced the **perceptron** in 1957, a trainable algorithm that learns optimal weights to classify inputs [^2]. This laid the foundation for modern neural networks and supervised learning.

# The Perceptron Learning Rule

The perceptron models a neuron that "fires" based on a weighted sum of inputs compared to a threshold.

- Given initial weights `w` and bias `b`, the perceptron makes a prediction for input `x^(i)` as:

```

If (w · x^(i) + b) > 0 → predict 1
Else                 → predict 0

```

## Weight and Bias Update Rule

For each training example `i`, the perceptron updates weights and bias using the following steps:

1. **Compute the prediction error**:

```

error = y^(i) - ŷ^(i)

```

where:
- `y^(i)` is the true label  
- `ŷ^(i)` is the predicted label

2. **Update the weights**: for each weight `w_j`, calculate:

```

Δw\_j = η × error × x\_j^(i)

```

where:
- `η` (eta) is the learning rate  
- `x_j^(i)` is the j-th feature of the input

3. **Update the bias**:

```

Δb = η × error

```

4. **Apply the updates**:

```

w\_j = w\_j + Δw\_j
b   = b + Δb

```

## Explanation

- If the prediction is **correct**, then `error = 0`, so no update is made.
- If the prediction is **wrong**, the weights and bias are nudged in the direction that reduces the error.
- This process repeats over all training samples until the model converges.
- **Convergence is guaranteed** if the classes are **linearly separable**.

---

# References

[^1]: McCulloch, W. S., & Pitts, W. (1943). *A Logical Calculus of the Ideas Immanent in Nervous Activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133.  
[^2]: Rosenblatt, F. (1957). *The Perceptron: A Perceiving and Recognizing Automaton*. Cornell Aeronautical Laboratory.
```
