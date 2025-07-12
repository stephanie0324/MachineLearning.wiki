# The Birth of Machine Learning

The idea of artificial neurons dates back to 1943, when Warren McCulloch and Walter Pitts proposed the first simplified model of a brain cell — the **McCulloch-Pitts (MCP) neuron** — representing it as a binary logic gate [^1].  
Building on this concept, **Frank Rosenblatt** introduced the **perceptron** in 1957, a trainable algorithm that learns optimal weights to classify inputs [^2]. This laid the foundation for modern neural networks and supervised learning.

---

# The Perceptron Learning Rule

The perceptron mimics a neuron that "fires" if the input-weight sum exceeds a threshold.

### Prediction

Given input vector `x^(i)`, weights `w`, and bias `b`, the perceptron outputs:
```
ŷ^(i) = 1 if (w · x^(i) + b) > 0
0 otherwise
```

### Weight Update Rule

For each training sample `i`:

1. **Compute the error**:  
   `error = y^(i) - ŷ^(i)`

2. **Update each weight `w_j`**:  
   `w_j ← w_j + η × error × x_j^(i)`

3. **Update the bias**:  
   `b ← b + η × error`

Where:
- `y^(i)` is the true label  
- `ŷ^(i)` is the predicted label  
- `η` is the learning rate  
- `x_j^(i)` is the j-th feature of the input

---

### Explanation

- If prediction is correct → `error = 0`, no update.  
- If prediction is wrong → weights and bias are adjusted to reduce future error.  
- Repeating this over the dataset leads to convergence (if the classes are linearly separable).

---

# References

[^1]: McCulloch, W. S., & Pitts, W. (1943). *A Logical Calculus of the Ideas Immanent in Nervous Activity*. Bulletin of Mathematical Biophysics, 5(4), 115–133.  
[^2]: Rosenblatt, F. (1957). *The Perceptron: A Perceiving and Recognizing Automaton*. Cornell Aeronautical Laboratory.
