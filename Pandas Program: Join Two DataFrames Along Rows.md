## Pandas Program: Join Two DataFrames Along Rows

### Aim
To combine two Pandas DataFrames row-wise into one DataFrame.

### Algorithm
1. Import Pandas.
2. Create the first DataFrame.
3. Create the second DataFrame with the same columns.
4. Use `pd.concat()` with `axis=0` and `ignore_index=True`.
5. Display the combined DataFrame.

### Program
```python
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'marks': [85, 90, 78, 92]
}
student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Eva', 'Frank', 'Grace', 'Henry'],
    'marks': [88, 76, 95, 81]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)
result = pd.concat([df1, df2], axis=0, ignore_index=True)
print(result)
```

![Program screenshot](images/05_join_dataframes_program.png)

### Output
![Output screenshot](images/05_join_dataframes_output.png)

### Result
Both DataFrames were combined row-wise successfully.