## Pandas Program: Create and Display a DataFrame with Custom Index Labels

### Aim
To create a Pandas DataFrame from a dictionary and assign custom row index labels.

### Algorithm
1. Import Pandas.
2. Create a dictionary containing student details.
3. Define custom index labels.
4. Create the DataFrame using `pd.DataFrame()`.
5. Display the DataFrame.

### Program
```python
import pandas as pd

exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine', 'James'],
    'score': [12.5, 9.0, 16.5, 11.0],
    'attempts': [1, 3, 2, 2],
    'qualify': ['yes', 'no', 'yes', 'yes']
}
labels = ['a', 'b', 'c', 'd']

df = pd.DataFrame(exam_data, index=labels)
print(df)
```

![Program screenshot](images/04_custom_index_dataframe_program.png)

### Output
![Output screenshot](images/04_custom_index_dataframe_output.png)

### Result
The DataFrame was created and displayed with the custom index labels successfully.