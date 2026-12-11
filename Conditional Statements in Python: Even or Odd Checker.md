# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
~~~
a = int(input("Enter a number: "))
if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
~~~
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 175040" src="https://github.com/user-attachments/assets/afff19f6-8f29-4e66-857b-35b9b12baae6" />

## Result
The program was executed successfully. It read the input, checked whether the number was divisible by 2 using a % 2 == 0, and printed the correct result (ODD for 7).
