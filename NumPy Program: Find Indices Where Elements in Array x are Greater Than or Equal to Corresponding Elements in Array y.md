## NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

### Aim
To find indices where each element in array `x` is greater than or equal to its corresponding element in array `y`.

### Algorithm
1. Import NumPy.
2. Create two arrays of equal length.
3. Compare them using `x >= y`.
4. Use `np.where()` to find the matching indices.
5. Display the result.

### Program
import numpy as np

x = np.array([10, 5, 8, 2]) y = np.array([6, 5, 9, 1])

indices = np.where((x > y) | (x == y)) print(indices)
### Output
<img width="447" height="246" alt="22" src="https://github.com/user-attachments/assets/a53bc454-5b5a-4e37-b9ba-95f5709a52f2" />

### Result
The indices satisfying the condition `x >= y` were found successfully.
