
# EIGENVALUES-AND-EIGENVECTORS

## Aim:
To write a Python program to find the Eigenvalues and Eigenvectors.

## Equipment Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm:

**Step 1:** Import the required library NumPy as `np`.

**Step 2:** Define the input matrix.

**Step 3:** Using `np.linalg.eig()`, we get two results: the first is the eigenvalues and the second is the eigenvectors of the given matrix.

**Step 4:** Display the eigenvalues and eigenvectors using `print()`.

## Program:

```python
# Program to find the eigenvalues and eigenvectors.
# Developed by: UDHAYA DHARSHINI T
# Register Number: 212225230288

import numpy as np

matrix = ([[-2, 2, -3],
           [2, 1, -6],
           [-1, -2, 0]])

eigen_values, eigen_vector = np.linalg.eig(matrix)

print("Eigen values are {} and Eigen Vectors are {}".format(eigen_values, eigen_vector))
```


## Output:
<img width="1920" height="1140" alt="Screenshot 2026-02-14 082826" src="https://github.com/user-attachments/assets/1a4f8baa-3f40-4085-bd3b-940774627565" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
