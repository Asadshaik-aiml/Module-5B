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
# Column-wise sorting of a 2D array using NumPy

import numpy as np

r = int(input())
c = int(input())

data = []
for i in range(r):
    data.append(list(map(int, input().split())))

arr = np.array(data)

sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Sorted column-wise:")
print(sorted_arr)
```

## Output
```
3
3
3 1 2
9 7 8
6 4 5
Original array:
[[3 1 2]
 [9 7 8]
 [6 4 5]]
Sorted column-wise:
[[3 1 2]
 [6 4 5]
 [9 7 8]]
```
## Result
Thus, the NumPy program to sort each column of a 2D array in ascending order using np.sort() with axis=0 was written and executed successfully, and the output was verified.
