# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim

To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list using `try-except` statements.

## 🧠 Algorithm

1. Define a list `list1` with some integer elements.
2. Use a `try-except` block.
3. Inside the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
4. If an `IndexError` occurs, execute the `except` block.
5. Print the custom message `"You're out of list range"`.
6. End the program.

## 🧾 Program

```python
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## 📤 Output

```text
You're out of list range
```

## ✅ Result

Thus, the Python program to handle an `IndexError` using `try-except` exception handling statements was successfully executed.
