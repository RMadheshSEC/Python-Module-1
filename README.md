## Questuion-1:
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
## Questuion-2:

# Ex 1:Datatypes-Boolean Expression Evaluation in Python

## 🎯 Aim
To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

## 🧠 Algorithm
1. Set variable `a` to the result of the expression `0 == True`.
2. Set variable `b` to the result of the expression `False == False`.
3. Set variable `c` to the result of the expression `True + True`.
4. Set variable `d` to the result of the expression `False + 9`.
5. Print the value of `a` with the label "a is".
6. Print the value of `b` with the label "b is".
7. Print the value of `c` with the label "c:".
8. Print the value of `d` with the label "d:".

## 💻 Program
~~~
a = 0 == True
b = False == False
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
~~~

## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 175137" src="https://github.com/user-attachments/assets/6de411df-a3c1-45cd-97e3-62fa708520cd" />

## Result
The program was executed successfully. 0 == True evaluated to False, False == False to True, True + True to 2, and False + 9 to 9, since Python treats True as 1 and False as 0 in arithmetic.
## Questuion-3:
# Datatypes-Character Literal in Python

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Print the character `'T'`.
2. Print the character `'a'`.

## 🧾 Program
```
print('T')
print('a')
```
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 175234" src="https://github.com/user-attachments/assets/35b3c0e4-7220-4cfa-a57b-dde43c00d454" />

## Result
The program was executed successfully and printed the characters T and a as expected.
## Questuion-4:
# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 175337" src="https://github.com/user-attachments/assets/a8ee0316-b389-4bd4-8ba5-c68ee7dbe304" />

## Result
The program was executed successfully. It created the complex number from the two integer inputs and printed the number along with its real and imaginary parts (3+4j, real part 3.0, imaginary part 4.0).
## Questuion-5:
# Datatypes-Read and Print a String in Python

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
```
men_stepped_on_the_moon = input("Enter a string: ")
print(men_stepped_on_the_moon)
```
## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 175447" src="https://github.com/user-attachments/assets/d115f324-ea60-498e-8eec-3b9cc681e944" />

## Result
The program was executed successfully. It read the string entered by the user, stored it in the variable, and printed it back unchanged.
