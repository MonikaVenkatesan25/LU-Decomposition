# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Start the algorithm.
2. Import `os` and set `os.environ["OPENBLAS_NUM_THREADS"] = "1"` to limit BLAS threads.
3. Import `numpy` as `np`, and import `lu_factor` and `lu_solve` from `scipy.linalg`.
4. Read matrix `A` and right-hand side `B` using `input()`, evaluate them, and convert them to NumPy arrays.
5. Factorize matrix `A` using `lu_factor(A)` to obtain `lu` and pivot indices `piv`.
6. Solve the linear system using `lu_solve((lu, piv), B)` to find `X` and print `X`.
7. Import `lu` from `scipy.linalg` to compute the `L` and `U` matrices.
8. Read matrix `A` using `input()`, evaluate it, and convert it to a NumPy array.
9. Decompose `A` using `lu(A)` to get `P`, `L`, and `U`.
10. Print `L` and `U`, then stop the algorithm.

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

