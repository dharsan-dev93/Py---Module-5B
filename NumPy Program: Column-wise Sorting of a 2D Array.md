## NumPy Program: Column-wise Sorting of a 2D Array

### Aim
To sort the elements in each column of a 2D NumPy array in ascending order.

### Algorithm
1. Import NumPy.
2. Create a two-dimensional array.
3. Use `np.sort()` with `axis=0` to sort each column.
4. Print the original and sorted arrays.

### Program
```python
import numpy as np

arr = np.array([[9, 3, 7],
                [4, 8, 2],
                [6, 1, 5]])

sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Array after sorting each column:")
print(sorted_arr)
```

![Program screenshot](images/01_column_wise_sorting_program.png)

### Output
![Output screenshot](images/01_column_wise_sorting_output.png)

### Result
The 2D array was sorted column-wise in ascending order successfully.