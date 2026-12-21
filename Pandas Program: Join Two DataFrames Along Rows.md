## EX 25:🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

## 💻 Program
```
import pandas as pd

student_data1 = {
    'Name': ['Alex', 'Bob'],
    'Marks': [85, 90]
}

student_data2 = {
    'Name': ['Clarke', 'David'],
    'Marks': [78, 92]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

new_df = pd.concat([df1, df2], axis=0)

print(f"The first DataFrame is:\n{df1}\n")
print(f"The second DataFrame is:\n{df2}\n")
print(f"The combined DataFrame is:\n{new_df}")
```
## Output

<img width="926" height="537" alt="image" src="https://github.com/user-attachments/assets/3eec6deb-25f5-4a92-9da1-5194e541a0ec" />


## Result
Thus, the Python Pandas program to join two DataFrames row-wise using pd.concat() was successfully implemented and executed, and the output was verified.
