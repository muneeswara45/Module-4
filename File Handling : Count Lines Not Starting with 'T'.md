# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim

To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm

1. Open the file `story.txt` in read mode.
2. Initialize a counter variable `count` to zero.
3. Iterate through each line of the file.
4. Check whether the line starts with the alphabet `'T'` using the `startswith()` method.
5. If the line does not start with `'T'`, increment the counter by 1.
6. Print the final count.
7. Close the file and end the program.

## 🧾 Program

```python
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print(count)
```

## 📤 Output

**Sample content of `story.txt`:**

```text
The sun rises in the east.
A beautiful morning.
Today is a good day.
Python is easy to learn.
The sky is blue.
```

**Output:**

```text
2
```

## ✅ Result

Thus, the Python program to count the number of lines that do not start with the alphabet `'T'` in a text file using file handling operations was successfully executed.
