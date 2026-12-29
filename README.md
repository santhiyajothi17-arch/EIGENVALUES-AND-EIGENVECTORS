# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
## **Algorithm:**

**Step 1:** Import the NumPy library using `import numpy as np`.

**Step 2:** Create a matrix using the `np.array()` function with the given elements.

**Step 3:** Use the `np.linalg.eig()` function to find the eigenvalues and eigenvectors of the given matrix.

**Step 4:** Display the eigenvalues and eigenvectors using the `print()` statement.
## Program:
```
#Program to find the eigen values and eigen vectors.
import numpy as np
A=np.array([[2,2],[1,3]])
Values,Vectors=np.linalg.eig(A)
print(f"Eigen values are {Values} and Eigen Vectors are {Vectors}")
#Developed by: G.SANTHIYA
#RegisterNumber: 25017564
```

## Output:
<img width="1474" height="708" alt="image" src="https://github.com/user-attachments/assets/f0a8c95a-022a-42cf-b674-38028755367e" />
<img width="1495" height="286" alt="image" src="https://github.com/user-attachments/assets/c6ac47b2-ac74-4431-be2a-8a8fb98a6d46" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
