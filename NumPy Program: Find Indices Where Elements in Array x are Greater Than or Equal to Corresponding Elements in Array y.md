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
```python
import numpy as np

x = np.array([10, 20, 30, 40, 50])
y = np.array([15, 20, 25, 35, 60])

indices = np.where(x >= y)[0]

print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices)
```

![Program screenshot](images/02_find_indices_program.png)

### Output
![Output screenshot](images/02_find_indices_output.png)

### Result
The indices satisfying the condition `x >= y` were found successfully.