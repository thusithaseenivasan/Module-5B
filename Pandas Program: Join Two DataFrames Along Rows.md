# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Alice', 'Bob', 'Charlie'],
    'marks': [85, 90, 75]
}

student_data2 = {
    'student_id': ['S4', 'S5', 'S6'],
    'name': ['David', 'Eva', 'Frank'],
    'marks': [80, 95, 88]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df = pd.concat([df1, df2], axis=0)

print(df)
```
## Output
<img width="1316" height="541" alt="image" src="https://github.com/user-attachments/assets/9f9d8f63-bf56-4a99-9be1-251fa5f9678b" />

## Result
thus the program executed successfully
