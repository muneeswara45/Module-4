# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim

To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm

1. Get the radius of the circle as input from the user.
2. Create a class named `cse`.
3. Define a method named `mech` inside the class.
4. Calculate the area using the formula:
   `Area = 3.14 * r * r`
5. Create an object of the class.
6. Call the `mech` method using the object and pass the radius.
7. Print the calculated area.
8. End the program.

## 🧾 Program

```python
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print(area)

r = float(input())

obj = cse()
obj.mech(r)
```

## 📤 Output

**Example:**

```text
Input:
5

Output:
78.5
```

## ✅ Result

Thus, the Python program to calculate the area of a circle using a class named `c
