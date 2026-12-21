## EX 21:NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

arr = np.array([
    [9, 4, 7],
    [2, 8, 1],
    [5, 3, 6]
])

sorted_arr = np.sort(arr, axis=0)

print(f"The original array is:\n{arr}")
print(f"\nThe column-wise sorted array is:\n{sorted_arr}")
```
## Output

<img width="921" height="376" alt="image" src="https://github.com/user-attachments/assets/9608b176-2b66-4edf-97e0-b77c81c4802f" />


## Result
Thus, the Python NumPy program to sort the elements of each column in a 2D array in ascending order was successfully implemented and executed, and the output was verified.

