# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim

To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm

1. Import the `re` module.
2. Initialize an empty list `l1` to store the filtered results.
3. Define a list of words:
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list.
5. Use `re.search(r"e", i)` to check whether the word contains the letter `'e'`.
6. If the letter `'e'` is not found, append the word to `l1`.
7. Print the final filtered list.
8. End the program.

## 🧾 Program

```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)
```

## 📤 Output

```text
['goal', 'sit']
```

## ✅ Result

Thus, the Python program to filter words that do not contain the letter `'e'` from a list using regular expressions was successfully executed.
