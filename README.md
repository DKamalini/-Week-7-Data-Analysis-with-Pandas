# Week-7-Data-Analysis-with-Pandas

to analyse and manipulate data we have to follow this steps:

*Step 1: Install and Import Pandas*

-pip install pandas

 ```python

import pandas as pd

```

*Step 2: Load a CSV file*

-Suppose you have a file called students.csv:

```python

Name,Math,Science,English

Asha,85,90,78

Rahul,70,65,80

Sneha,95,88,92

Vikram,60,72,68

```

Load it:

```python

df = pd.read_csv("students.csv")

print(df)

```

*Step 3: Use Pandas Functions*

*See first rows:

```python

print(df.head())

```

*Describe statistics:

```python

print(df.describe())

```

*Group by example:

```python

print(df.groupby("Name")["Math"].mean())

```
*Step 4: Task – Analyze Student Marks*

-Example: Find average marks per subject

```python

print("Average Marks:")

print(df.mean(numeric_only=True))

```

-Find the topper in Science

```python

topper = df.loc[df["Science"].idxmax()]

print("Topper in Science:", topper["Name"])

```

-Calculate total marks for each student

```python

df["Total"] = df["Math"] + df["Science"] + df["English"]

print(df)


