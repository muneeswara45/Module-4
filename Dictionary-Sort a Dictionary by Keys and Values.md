# 🔤 Dictionary – Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:

- Alphabetically by keys.
- Alphabetically by values.

---

## 🎯 Aim

To write a Python program that sorts a dictionary's keys and values in alphabetical order.

## 🧠 Algorithm

1. Start the program.
2. Define a dictionary with key-value pairs.
3. **Sort by Keys:**
   - Use `sorted(dictionary.items())`.
   - Convert the sorted items into a dictionary using `dict()`.
4. **Sort by Values:**
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`.
   - Convert the sorted items into a dictionary using `dict()`.
5. Display the original dictionary.
6. Print the dictionary sorted by keys.
7. Print the dictionary sorted by values.
8. End the program.

---

## 🧪 Program

```python
dictionary = {
    'c': 'banana',
    'a': 'orange',
    'b': 'apple'
}

sorted_by_keys = dict(sorted(dictionary.items()))

sorted_by_values = dict(
    sorted(dictionary.items(), key=lambda item: item[1])
)

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

## 📤 Sample Output

```text
Original Dictionary: {'c': 'banana', 'a': 'orange', 'b': 'apple'}
Sorted by Keys: {'a': 'orange', 'b': 'apple', 'c': 'banana'}
Sorted by Values: {'b': 'apple', 'c': 'banana', 'a': 'orange'}
```

---

## ✅ Result

Thus, the Python program to sort a dictionary alphabetically by keys and values using the `sorted()` function and `lambda` expression was successfully executed.
