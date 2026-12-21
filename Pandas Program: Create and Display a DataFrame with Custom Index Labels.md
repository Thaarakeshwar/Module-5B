## EX 24:Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

## 💻 Program
```
import pandas as pd
import numpy as np

exam_data = {
    'name': ['Alex', 'Bob', 'Clarke', 'David', 'Eva'],
    'score': [85, 90, 78, 92, 88],
    'attempts': [1, 2, 1, 3, 2],
    'qualify': ['Yes', 'Yes', 'No', 'Yes', 'Yes']
}

labels = ['a', 'b', 'c', 'd', 'e']

df = pd.DataFrame(exam_data, index=labels)

print(f"The DataFrame is:\n{df}")
```
## Output

<img width="926" height="327" alt="image" src="https://github.com/user-attachments/assets/c639085b-82eb-429f-abfc-649f742d4b6b" />


## Result
Thus, the Python Pandas program to create and display a DataFrame using a dictionary with custom index labels was successfully implemented and executed, and the output was verified.
