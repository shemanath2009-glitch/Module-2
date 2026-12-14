# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program

import math

n = int(input("Enter the number of rows: "))

for i in range(n):
    # Print leading spaces to shape the triangle
    print(" " * (n - i - 1), end="")
    # Compute and print each value in row i
    for k in range(i + 1):
        c = math.factorial(i) // (math.factorial(k) * math.factorial(i - k))
        print(c, end=" ")
    print()

## Sample Output

<img width="1843" height="378" alt="image" src="https://github.com/user-attachments/assets/ccefb6b3-c645-4444-b5bf-d3d22358ba8c" />


## Result

"The Python program generating Pascal's Triangle was written and executed successfully. Using the binomial formula C(n, k) = n!/(k!(n−k)!), the program printed the requested number of rows. For an input of 5 rows, the output was the familiar triangle with rows 1; 1 1; 1 2 1; 1 3 3 1; and 1 4 6 4 1."
