# Day-33 Pandas Series

Introduction

A Pandas Series is a one-dimensional labeled array capable of holding data of any type (integers, floats, strings, objects). It is similar to a column in a table and is one of the core data structures in Pandas.

---

What You’ll Learn

 What a Pandas Series is
 Creating Series from lists, dictionaries, and NumPy arrays
 Indexing and slicing
 Accessing elements using labels and positions
 Performing vectorized operations
 Useful Series attributes and methods

---

Creating a Pandas Series

From a List

```python
import pandas as pd

data = pd.Series([10, 20, 30, 40])
print(data)
```

With Custom Index

```python
data = pd.Series([10, 20, 30, 40], index=["a", "b", "c", "d"])
print(data)
```

From a Dictionary

```python
scores = {"Math": 85, "Science": 90, "English": 88}
series = pd.Series(scores)
print(series)
```

---

Accessing Data

```python
print(series["Math"])     # By label
print(series[0])          # By position
print(series[1:3])        # Slicing
```

---

operations on Series

```python
print(series + 5)
print(series.mean()
print(series.max())
print(series.min())
```

Pandas Series support vectorized operations, making them faster and cleaner than traditional loops.

---

Important Attributes

```python
series.values
series.index
series.dtype
series.shape
```

---

Key Takeaways

 Pandas Series are labeled, unlike NumPy arrays
 They simplify data manipulation and analysis
 Form the base for Pandas DataFrames
 Widely used in data science and machine learning pipelines

