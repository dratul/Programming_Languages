# 5.5 Mini Demo: IoT Sensor Simulation

This tutorial shows a simple IoT sensor simulation in Python. We generate sample solar-panel voltage readings for a community centre, store them in a list, and print their average.

## Example

```python
import random

solar_voltage_readings = []

for _ in range(5):
    reading = round(random.uniform(15, 20), 2)
    solar_voltage_readings.append(reading)

print("Solar-panel readings (V):", solar_voltage_readings)
print("Average voltage (V):", round(sum(solar_voltage_readings) / len(solar_voltage_readings), 2))
```

**Sample Output:**

```text
Solar-panel readings (V): [17.18, 19.35, 16.86, 18.94, 17.12]
Average voltage (V): 17.89
```

## Explanation

* `random.uniform(15, 20)` generates a sample voltage between 15 and 20 volts.
* Each value is appended to the list.
* The program computes the average voltage using `sum()` and `len()`.

## Real-World Meaning

This is similar to how an IoT system could collect solar-panel values, store them, and analyze them for monitoring.

## Key Points

* Python can simulate electronics sensor readings for a local project.
* Lists are used to store readings.
* Basic statistics such as average can be computed easily.

## Plot the readings (Week 15 extension)

This short extension uses Matplotlib from [Unit 5.4](Unit_05_04_Matplotlib_Intro.md)
to plot five simulated temperature readings. Install Matplotlib as shown in
that lesson, or run the example in Google Colab.

```python
import random
import matplotlib.pyplot as plt

temperatures = [round(random.uniform(20, 35), 1) for _ in range(5)]
measurements = range(1, len(temperatures) + 1)

print("Temperatures (°C):", temperatures)
print("Average temperature (°C):", round(sum(temperatures) / len(temperatures), 1))

plt.plot(measurements, temperatures, marker="o")
plt.title("Simulated IoT Temperature Readings")
plt.xlabel("Measurement")
plt.ylabel("Temperature (°C)")
plt.show()
```

Each run can produce different temperatures. The graph displays the five
readings in the order they were generated.

## Complete Generate → Store → Analyse → Plot Example

This example combines the other Unit 5 topics. It generates readings, saves
them to a CSV file, reads the values back, calculates NumPy statistics, and
plots the readings.

```python
import csv
import random

import matplotlib.pyplot as plt
import numpy as np

random.seed(7)
temperatures = [round(random.uniform(20, 35), 1) for _ in range(5)]

with open("sensor_readings.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["Measurement", "Temperature"])
    for measurement, temperature in enumerate(temperatures, start=1):
        writer.writerow([measurement, temperature])

with open("sensor_readings.csv", "r", newline="") as file:
    reader = csv.DictReader(file)
    readings = np.array([float(row["Temperature"]) for row in reader])
print("Readings:", readings)
print("Average:", np.mean(readings))
print("Minimum:", np.min(readings))
print("Maximum:", np.max(readings))

plt.plot(range(1, 6), readings, marker="o")
plt.xlabel("Measurement")
plt.ylabel("Temperature (°C)")
plt.title("Simulated IoT Temperature Readings")
plt.show()
```

This form of the mini-demo has four stages:

1. **Generate** sample readings with `random`.
2. **Store** each reading in `sensor_readings.csv`.
3. **Analyse** the NumPy array with `np.mean()`, `np.min()`, and `np.max()`.
4. **Plot** the readings with Matplotlib.

## Practice Tutorials

1. Generate five random temperature readings and print them.
2. Print readings only when the temperature exceeds a threshold.
3. Plot three generated sensor readings using Matplotlib.
4. Simulate hourly readings for a week and find the daily maximum.
5. Save generated sensor readings to a CSV file and read their average.
6. Simulate five solar-panel voltage readings and print the average value.
7. Generate a list of phone battery readings and display the maximum and minimum values.

---

## Related topics
- [Python data structures](Unit_05_01_Python_Data_Structures.md)
- [Python file handling](Unit_05_02_Python_File_Handling.md)
- [NumPy introduction](Unit_05_03_NumPy_Intro.md)
- [Matplotlib introduction](Unit_05_04_Matplotlib_Intro.md)
- [IoT sensor simulation](Unit_05_05_IoT_Sensor_Simulation.md)

---


[Back to syllabus](../README.md)
