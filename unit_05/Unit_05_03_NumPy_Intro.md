# 5.3 What is *NumPy* ?

NumPy is a Python library used for numerical computing. It provides efficient arrays and functions for mathematical operations for fast numerical computing. Its main object is the ndarray (ndimensional array): a grid of values of one data type stored together in memory, on which arithmetic works
element by element without writing loops.

## Syntax

Run this command in a terminal or command prompt, not in the Python interpreter:

```text
python -m pip install numpy
```

To check that NumPy is installed and display its version, run:

```text
python -c "import numpy as np; print(np.__version__)"
```

### Creating a NumPy Array

```python
import numpy as np #(np is the usual short name)

solar_panel_readings = np.array([1, 2, 3, 4, 5])
print(solar_panel_readings)
```

**Output:**

```text
[1 2 3 4 5]
```

## Mean of an Array

```python
import numpy as np

rainfall_readings = np.array([10, 20, 30, 40])
print(np.mean(rainfall_readings))
```

**Output:**

```text
25.0
```

## Simple Arithmetic

```python
import numpy as np

morning_sensor_readings = np.array([1, 2, 3])
evening_sensor_readings = np.array([4, 5, 6])

print(morning_sensor_readings + evening_sensor_readings)
print(morning_sensor_readings * 2)
```

**Output:**

```text
[5 7 9]
[2 4 6]
```

## Array Shape and Data Type

The shape of an array describes the number of elements in each dimension:

```python
import numpy as np

matrix = np.array([[10, 20, 30],
                   [40, 50, 60]])

print(matrix.shape)
print(matrix.dtype)
print(matrix.sum(axis=0))
print(matrix.sum(axis=1))
```

`shape` is `(2, 3)` for a 2-row, 3-column array. `sum(axis=0)` adds down the columns; `sum(axis=1)` adds across the rows.

NumPy performs element-wise arithmetic only when the arrays have compatible shapes. This differs from Python list arithmetic, where `+` joins or concatenates lists instead of adding numbers element by element.

## Why Use NumPy?

NumPy arrays are faster and more efficient than Python lists for mathematical work. They are commonly used in data science, machine learning, and engineering calculations.

## Key Points

* NumPy is used for scientific and numerical computation.
* Arrays are created using `np.array()`.
* Functions like `np.mean()` help compute statistical values.
* Arithmetic can be performed element-wise on arrays.

## Practice Tutorials

1. Create a NumPy array from five numbers.
2. Print the maximum and minimum values in a NumPy array.
3. Add 10 to every element in a NumPy array.
4. Create a 3x3 array and calculate the sum of each row.
5. Generate 20 random sensor readings and calculate their mean and standard deviation.
6. Create a NumPy array of five solar-panel readings and print the mean value using `np.mean()`.
7. Create a 2x3 NumPy array and print the row-wise and column-wise sums.

---

[Next topic: Introduction to Matplotlib](Unit_05_04_Matplotlib_Intro.md)

## Related topics
- [Python data structures](Unit_05_01_Python_Data_Structures.md)
- [Python file handling](Unit_05_02_Python_File_Handling.md)
- [NumPy introduction](Unit_05_03_NumPy_Intro.md)
- [Matplotlib introduction](Unit_05_04_Matplotlib_Intro.md)
- [IoT sensor simulation](Unit_05_05_IoT_Sensor_Simulation.md)

---


[Back to syllabus](../README.md)
