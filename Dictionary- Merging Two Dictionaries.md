# Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim

To write a Python program that merges **two dictionaries** and combines their key-value pairs using the dictionary unpacking operator (`**`).

## 🧠 Algorithm

1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function named `merge()` that accepts two dictionaries as arguments.
3. Use the `**` unpacking operator to merge both dictionaries.
4. If a key exists in both dictionaries, the value from `dict2` overwrites the value from `dict1`.
5. Return the merged dictionary.
6. Call the `merge()` function and print the result.
7. End the program.

## 🧾 Program

```python id="p8x2mw"
def merge(dict1, dict2):
    return {**dict1, **dict2}

dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'d': 40, 'e': 50, 'f': 60}

result = merge(dict1, dict2)

print(result)
```

## 📤 Output

```text id="x8m3qv"
{'a': 10, 'b': 20, 'c': 30, 'd': 40, 'e': 50, 'f': 60}
```

## ✅ Result

Thus, the Python program to merge two dictionaries using the dictionary unpacking operator (`**`) was successfully executed.
