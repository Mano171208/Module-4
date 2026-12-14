# Module-4 — Python Lab Record Programs

Complete Python programs, verified outputs, and results for **Module-4**.

## Exercises

1. [Classes and Objects: Calculate the Area of a Circle](./Classes%20and%20Objects%3A%20Calculate%20the%20Area%20of%20a%20Circle.md)
2. [Dictionary- Merging Two Dictionaries](./Dictionary-%20Merging%20Two%20Dictionaries.md)
3. [Dictionary-Sort a Dictionary by Keys and Values](./Dictionary-Sort%20a%20Dictionary%20by%20Keys%20and%20Values.md)
4. [Exception Handling: Avoiding Index Errors](./Exception%20Handling%3A%20Avoiding%20Index%20Errors.md)
5. [File Handling : Count Lines Not Starting with 'T'](./File%20Handling%20%3A%20Count%20Lines%20Not%20Starting%20with%20%27T%27.md)

---

## 1. Classes and Objects: Calculate the Area of a Circle

### Aim

To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

### Program

```python
import math


class cse:
    def mech(self, r):
        area = math.pi * r * r
        print(f"Area of the circle: {area:.2f}")


radius = float(input("Enter the radius of the circle: "))
obj = cse()
obj.mech(radius)
```

### Output

```text
Enter the radius of the circle: 5
Area of the circle: 78.54
```

### Result

Thus, the Python program to calculate the area of a circle using class cse and method mech was written, executed, and verified successfully.

---

## 2. Dictionary- Merging Two Dictionaries

### Aim

To write a Python program that merges **two dictionaries** and combines their key-value pairs.

### Program

```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}


def merge():
    return {**dict1, **dict2}


merged_dict = merge()
print("Dictionary 1:", dict1)
print("Dictionary 2:", dict2)
print("Merged Dictionary:", merged_dict)
```

### Output

```text
Dictionary 1: {'a': 1, 'b': 2}
Dictionary 2: {'b': 3, 'c': 4}
Merged Dictionary: {'a': 1, 'b': 3, 'c': 4}
```

### Result

Thus, the Python program to merge two dictionaries using the ** unpacking operator was written, executed, and verified successfully.

---

## 3. Dictionary-Sort a Dictionary by Keys and Values

### Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

### Program

```python
dictionary = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'crimson'}

sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

### Output

```text
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'crimson'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'crimson', 'grape': 'purple'}
Sorted by Values: {'cherry': 'crimson', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

### Result

Thus, the Python program to sort a dictionary alphabetically by keys and values was written, executed, and verified successfully.

---

## 4. Exception Handling: Avoiding Index Errors

### Aim

To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

### Program

```python
list1 = [10, 20, 30, 40]
try:
    print("Element at index 5:", list1[5])
except IndexError:
    print("You're out of list range")
```

### Output

```text
You're out of list range
```

### Result

Thus, the Python program to handle IndexError using a try-except block was written, executed, and verified successfully.

---

## 5. File Handling : Count Lines Not Starting with 'T'

### Aim

To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

### Program

```python
with open("story.txt", "r") as file:
    count = 0
    for line in file:
        if not line.startswith('T'):
            count += 1
print("Number of lines not starting with 'T':", count)
```

### Output

```text
Number of lines not starting with 'T': 3
```

### Result

Thus, the Python program to count the number of lines in story.txt not starting with 'T' was written, executed, and verified successfully.
