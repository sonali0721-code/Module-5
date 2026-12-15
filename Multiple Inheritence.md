# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 

```python
class Calculation1:
    def Summation(self, a, b):
        return a + b

class Calculation2:
    def Subtraction(self, a, b):
        return a - b

class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

d = Derived()
print("Addition:", d.Summation(num1, num2))
print("Subtraction:", d.Subtraction(num1, num2))
print("Division:", d.Division(num1, num2))
```

## Output Example

```text
Enter first number: 20
Enter second number: 5
Addition: 25
Subtraction: 15
Division: 4.0
```

![Question-5 Output](screenshots/Question-5.png)

## Result

Thus the Python program demonstrating multiple inheritance was executed successfully and the output was verified.
