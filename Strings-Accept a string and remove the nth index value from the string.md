# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
def remove(word,letter):

    global a
    
    a = ""
    
    for i in word:
    
        if i != letter:
        
            a += i
            
a = ""

word = input("Enter a string: ")

letter = input("Enter a letter to remove: ")

remove(word,letter)

print(a)
## Output
<img width="702" height="228" alt="Screenshot 2026-12-11 124314" src="https://github.com/user-attachments/assets/6efc576b-109e-4789-8f1e-040850b686e0" />

## Result
Thus the python program to accepts a string and remove the given character is successfully done.
