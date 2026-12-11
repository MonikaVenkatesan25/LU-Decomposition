# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Start the program.
2. Configure Environment:Import the `os` module and set `os.environ["OPENBLAS_NUM_THREADS"] = "1"` to restrict OpenBLAS to a single thread and prevent multi-threading overhead.
3. Import Libraries:
   - Import `numpy` as `np` for creating and manipulating multidimensional matrix arrays.
   - Import the `lu` function from the `scipy.linalg` module to perform LU matrix factorization.
4. Read Input Matrix:
   - Prompt the user to enter a square matrix in nested list format (e.g., `[[2, 5, 8], [5, 2, 2], [7, 5, 6]]`) using `input()`.
   - Parse the input string into a Python list structure using `eval()`.
   - Convert the parsed list into a 2D NumPy array and store it in variable `A` using `np.array()`.
5. Perform LU Decomposition (`P, L, U = lu(A)`):
   - Apply partial pivoting to reorder the rows of matrix `A` if necessary to avoid division by zero and ensure numerical stability, generating the Permutation matrix (`P`)
   - Use Gaussian elimination to eliminate all elements below the main diagonal of the pivoted matrix to form the Upper triangular matrix (`U`).
   - Record the row multipliers used during the elimination steps below the main diagonal (with `1`s along the main diagonal) to construct the Lower triangular matrix (`L`)
   - Return the three decomposed matrices `P`, `L`, and `U` satisfying the relation $A = P \cdot L \cdot U$.
6. Display Results:
   - Print the lower triangular matrix `L` to the console using `print(L)`.
   - Print the upper triangular matrix `U` to the console using `print(U)`.
7. Stop the program.

## Program:
(i) To find the L and U matrix
```
/*
Program to find L and U matrix using LU decomposition.
Developed by: Monika V
RegisterNumber: 212225100028
/*
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: Monika V
RegisterNumber: 212225100028
*/
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,piv=lu_factor(A)
X=lu_solve((lu,piv),B)
print(X)
```

## Output:
<img width="1164" height="628" alt="image" src="https://github.com/user-attachments/assets/059a8fe0-b1b2-43b8-be29-321e09599d0a" />

<img width="1161" height="666" alt="image" src="https://github.com/user-attachments/assets/3601186d-f0d3-4030-8d39-75433e212f25" />




## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

