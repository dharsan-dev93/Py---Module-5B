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
import numpy as np import pandas as pd

exam_data = { 'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily', 'Michael', 'Matthew', 'Laura', 'Kevin', 'Jonas'], 'score': [12.5, 9.0, 16.5, np.nan, 9.0, 20.0, 14.5, np.nan, 8.0, 19.0], 'attempts': [1, 3, 2, 3, 2, 3, 1, 1, 2, 1], 'qualify': ['yes', 'no', 'yes', 'no', 'no', 'yes', 'yes', 'no', 'no', 'yes'] }

labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j']

df = pd.DataFrame(exam_data, index=labels) print(df)
### Output
<img width="1151" height="610" alt="24" src="https://github.com/user-attachments/assets/521d1810-5e64-403e-aee4-7aa61de81b1c" />

### Result
The DataFrame was created and displayed with the custom index labels successfully.
