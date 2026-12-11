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
