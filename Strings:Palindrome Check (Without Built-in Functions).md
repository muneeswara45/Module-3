# Strings – Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim

To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm

1. Assign the string `"google"` to a variable `s`.
2. Reverse the string manually using slicing (`[::-1]`).
3. Store the reversed string in a variable `rev`.
4. Compare the original string with the reversed string.
5. If both strings are equal, print `"Palindrome"`.
6. Otherwise, print `"Not a Palindrome"`.
7. End the program.

## 🧾 Program

```python id="k7v2pz"
s = "google"
rev = s[::-1]

if s == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

## 📤 Output

```text id="v8d2mx"
Not a Palindrome
```

## ✅ Result

Thus, the Python program to check whether the string `"google"` is a palindrome or not using string slicing was successfully executed.
