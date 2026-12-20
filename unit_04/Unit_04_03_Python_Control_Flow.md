# 4.3 Python Control Flow

Control flow determines which statements run and how often they run. Python uses indentation to show which statements belong to a decision or loop. Use consistent indentation, conventionally four spaces.

## `if`, `elif`, and `else`

An `if` statement runs its indented block when its condition is true. Use `elif` for another condition and `else` for the remaining case:

```python
battery_percent = float(input("Enter phone battery percentage: "))

if battery_percent >= 80:
    print("Battery status: Good")
elif battery_percent >= 20:
    print("Battery status: Low")
else:
    print("Battery status: Very low; consider charging.")
```

The conditions are checked from top to bottom. Once a condition is true, its block runs and the remaining branches are skipped.

For an input of `85`, the program displays:

```text
Enter phone battery percentage: 85
Battery status: Good
```

Comparison operators such as `>=` and `==` are often used in conditions. The `and`, `or`, and `not` operators can combine or reverse conditions.

## `for` Loops

Use a `for` loop to repeat a block for each value in a sequence. The `range()` function is commonly used to repeat a known number of times:

```python
for number in range(1, 6):
    print(number)
```

`range(1, 6)` produces the values `1`, `2`, `3`, `4`, and `5`. The stop value (`6`) is not included.

**Output:**

```text
1
2
3
4
5
```

## `while` Loops

Use a `while` loop to repeat a block as long as its condition is true:

```python
count = 1

while count <= 3:
    print(count)
    count = count + 1
```

Update the value that controls the condition so the loop eventually ends. Otherwise, the loop may continue indefinitely.

**Output:**

```text
1
2
3
```

## `break` and `continue`

* `break` immediately ends the closest loop.
* `continue` skips the rest of the current iteration and moves to the next one.

```python
for number in range(1, 6):
    if number == 3:
        continue
    print(number)
```

This prints `1`, `2`, `4`, and `5`; the iteration for LED channel `3` is skipped.

**Output:**

```text
1
2
4
5
```

### Loop and Condition Selection

* Use `for` with `range()` when the number of repetitions is known.
* Use `while` when repetition continues until a changing condition becomes false.
* Use `if` for a one-off decision, `elif` for several mutually tested alternatives, and `else` for the final alternative.

```python
count = 1
while count <= 3:
    print("Reading", count)
    count += 1
```

Keep the loop update visible. Without `count += 1`, a `while count <= 3` loop could continue forever.

## Key Points

* Indentation defines the blocks belonging to `if` statements and loops.
* Use `if`/`elif`/`else` to select between alternatives.
* Use `for` with `range()` for a known number of repetitions.
* Use `while` when repetition depends on a condition.
* `break` exits a loop; `continue` skips to its next iteration.

## Practice Tutorials

1. Check whether an integer is positive, negative, or zero using python.
2. Print all even numbers from 1 to 20.
3. Use a `while` loop to print a countdown.
4. Print a multiplication table using nested loops.
5. Count how many positive numbers the user enters before entering zero.
6. Write a Python program that checks whether the number of LED channels is even or odd using `if`/`else`.
7. Read a phone battery percentage and print a charging status using `if`/`elif`/`else`.

---

[Next topic: Python functions](Unit_04_04_Python_Functions.md)

## Related topics
- [Why Python](Unit_04_01_Why_Python.md)
- [Python basics](Unit_04_02_Python_Basics.md)
- [Python control flow](Unit_04_03_Python_Control_Flow.md)
- [Python functions](Unit_04_04_Python_Functions.md)

---


[Back to syllabus](../README.md)
