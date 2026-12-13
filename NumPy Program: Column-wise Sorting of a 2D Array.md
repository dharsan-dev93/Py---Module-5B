## NumPy Program: Column-wise Sorting of a 2D Array

### Aim
To sort the elements in each column of a 2D NumPy array in ascending order.

### Algorithm
1. Import NumPy.
2. Create a two-dimensional array.
3. Use `np.sort()` with `axis=0` to sort each column.
4. Print the original and sorted arrays.

### Program
import numpy as np

rows = int(input()) cols = int(input()) elements = [int(input()) for _ in range(rows * cols)] arr = np.array(elements).reshape(rows, cols)

sorted_arr = np.sort(arr, axis=0)

print(arr) print(sorted_arr)
### Output


### Result
The 2D array was sorted column-wise in ascending order successfully.
