Exception Handling in Python
Introduction
Exception handling is a way to manage errors that occur while a program is running. It prevents a program from stopping suddenly and allows us to display a meaningful message or take another action.
An exception is an error or unexpected event that interrupts the normal flow of a program. Python provides `try`, `except`, `else`, `finally`, and `raise` keywords to handle exceptions.
Objectives
Understand what exceptions are.
Learn how to use `try` and `except`.
Handle different types of exceptions.
Understand the purpose of `else` and `finally`.
Raise exceptions manually.
Create and use a custom exception.
1. Basic Try and Except
The `try` block contains code that may cause an error. The `except` block runs if an exception occurs.
```python
try:
    number = int(input("Enter a number: "))
    print("You entered:", number)
except ValueError:
    print("Invalid input! Please enter an integer.")
```
2. Handling Multiple Exceptions
A program can use more than one `except` block to handle different errors separately.
```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print("Result:", result)
except ValueError:
    print("Please enter a valid integer.")
except ZeroDivisionError:
    print("You cannot divide by zero.")
```
3. Using Else
The `else` block runs only when the `try` block completes without an exception.
```python
try:
    number = int(input("Enter a number: "))
except ValueError:
    print("Invalid number.")
else:
    print("Your number is:", number)
```
4. Using Finally
The `finally` block always runs, whether an exception occurs or not. It is commonly used for cleanup tasks.
```python
try:
    file = open("sample.txt", "r")
    print(file.read())
except FileNotFoundError:
    print("The file does not exist.")
finally:
    print("File operation finished.")
```
5. Raising an Exception
The `raise` keyword is used when we want to generate an exception ourselves.
```python
age = int(input("Enter your age: "))

if age < 0:
    raise ValueError("Age cannot be negative.")

print("Age:", age)
```
6. Custom Exception
A custom exception is an exception created by the programmer for a particular situation.
```python
class InvalidMarksError(Exception):
    pass

try:
    marks = int(input("Enter marks (0-100): "))

    if marks < 0 or marks > 100:
        raise InvalidMarksError("Marks must be between 0 and 100.")

    print("Your marks are:", marks)

except ValueError:
    print("Please enter marks as a whole number.")
except InvalidMarksError as error:
    print(error)
```
7. Exception Handling in File Operations
File operations can cause errors, for example, when a file does not exist or cannot be opened.
```python
try:
    with open("data.txt", "r") as file:
        content = file.read()
        print(content)
except FileNotFoundError:
    print("The requested file was not found.")
except PermissionError:
    print("You do not have permission to read this file.")
```
8. Practical Example: Simple Calculator
This example handles invalid input and division by zero.
```python
try:
    first = float(input("Enter first number: "))
    second = float(input("Enter second number: "))
    operator = input("Enter operator (+, -, *, /): ")

    if operator == "+":
        answer = first + second
    elif operator == "-":
        answer = first - second
    elif operator == "*":
        answer = first * second
    elif operator == "/":
        answer = first / second
    else:
        raise ValueError("Invalid operator.")

    print("Answer:", answer)

except ValueError as error:
    print("Input error:", error)
except ZeroDivisionError:
    print("Error: Division by zero is not allowed.")
```
Advantages of Exception Handling
It prevents a program from stopping unexpectedly.
It helps display understandable error messages.
It separates error-handling code from normal program logic.
It makes programs easier to test and maintain.
It helps a program respond safely to unexpected situations.
Conclusion
Exception handling is an important feature of Python. By using `try`, `except`, `else`, `finally`, and `raise`, programmers can manage runtime errors and make programs more reliable. Custom exceptions also allow programmers to handle special situations according to their program's needs.
How to Run
Install Python 3.
Download or clone this repository.
Open a terminal in the project folder.
Run:
```bash
python python_exception_handling.py
```
The file contains runnable examples of the concepts explained above.
