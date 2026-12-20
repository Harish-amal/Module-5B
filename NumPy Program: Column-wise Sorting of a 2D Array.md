# NumPy Program: Column-wise Sorting of a 2D Array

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

a = np.array([[3, 2, 1],
              [6, 5, 4],
              [9, 8, 7]])

print("Original Array:")
print(a)

b = np.sort(a, axis=0)

print("Column-wise Sorted Array:")
print(b)
```
## Output
<img width="1747" height="973" alt="image" src="https://github.com/user-attachments/assets/88505c1a-8e92-407b-9dbf-f7dfabd7742f" />

## Result
Thus, the NumPy program to sort the elements of a 2D array column-wise in ascending order using np.sort() with axis=0 was executed successfully.
