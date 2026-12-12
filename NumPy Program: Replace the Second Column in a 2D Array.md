## NumPy Program: Replace the Second Column in a 2D Array

### Aim
To replace the second column of a 2D array with a new column.

### Algorithm
1. Import NumPy.
2. Create a 2D array and a new column.
3. Delete column index 1 using `np.delete()`.
4. Insert the new column at index 1 using `np.insert()`.
5. Display the updated array.

### Program
```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])
new_column = np.array([20, 50, 80])

arr = np.delete(arr, 1, axis=1)
arr = np.insert(arr, 1, new_column, axis=1)

print("Updated array:")
print(arr)
```

![Program screenshot](images/03_replace_column_program.png)

### Output
![Output screenshot](images/03_replace_column_output.png)

### Result
The second column was replaced with the new column successfully.