# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
word = "google"
reversed_word = word[::-1]

if word == reversed_word:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")

## Output
The string is not a palindrome.

## Result
Thus, a Python program to check whether the string `"google"` is a palindrome by reversing it using slicing (`[::-1]`) and comparing it with the original string was written and executed successfully, and the output (`The string is not a palindrome.`) was verified.
