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
import pandas as pd

student_data1 = pd.DataFrame({ 'student_id': ['S1', 'S2', 'S3', 'S4'], 'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen', 'Edith Potts'], 'marks': [200, 210, 190, 222] })

student_data2 = pd.DataFrame({ 'student_id': ['S5', 'S6', 'S7', 'S8'], 'name': ['Scarlette Fisher', 'Carla Williamson', 'Dante Morse', 'Kaiser William'], 'marks': [201, 200, 198, 219] })

combined_df = pd.concat([student_data1, student_data2], axis=0) print(combined_df)
### Output
<img width="842" height="607" alt="25" src="https://github.com/user-attachments/assets/5a0258ea-21c4-4d4f-bb11-bd9f2d08a5c6" />

### Result
Both DataFrames were combined row-wise successfully.
