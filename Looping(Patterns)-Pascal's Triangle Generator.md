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
```
def fact(n):
    if n==0:
        return 1
    else:
        return n*fact(n-1)
a=int(input("Enter a number: "))
gap=a+4
x=' '
for i in range(1,a+1):
    if i==1:
        print(x*gap+'1')
    gap-=1
    print(x*gap+'1', end=" ")
    for j in range(1,i+1):
        print(fact(i)//(fact(j)*fact(i-j)), end=" ")
    print()
   ```

## Sample Output
<img width="577" height="286" alt="{57C7B830-0DB5-4AF6-9039-7D8FF5A3506A}" src="https://github.com/user-attachments/assets/b8924367-1b58-40c0-930b-54188c4d79cc" />

## Result
Code run successfully
