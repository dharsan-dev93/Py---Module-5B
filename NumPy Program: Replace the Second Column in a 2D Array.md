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
import numpy as np

rows = int(input()) cols = int(input()) elements = [int(input()) for _ in range(rows * cols)] arr = np.array(elements).reshape(rows, cols)

new_col_elements = [int(input()) for _ in range(rows)] new_col = np.array(new_col_elements)

temp_arr = np.delete(arr, 1, axis=1) updated_arr = np.insert(temp_arr, 1, new_col, axis=1)

print(updated_arr)
### Output

### Result
The second column was replaced with the new column successfully.
