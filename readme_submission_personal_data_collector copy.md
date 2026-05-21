# Interactive Personal Data Collector

## Project Overview
This is a simple Python program created as part of a Fundamental Programming project. The application collects personal information from the user through console input and displays the entered data along with its data type and memory address.

The program also calculates the user's birth year based on the entered age.

---

## Features
- Accepts user input for:
  - Name
  - Age
  - Height
  - Favorite Number
- Demonstrates different Python data types:
  - `str`
  - `int`
  - `float`
- Displays:
  - User-entered values
  - Variable data types
  - Memory addresses using `id()`
- Calculates estimated birth year
- Provides a simple interactive console experience

---

## Technologies Used
- Python 3

---

## Program Workflow
1. Display welcome message
2. Ask the user to enter personal details
3. Store the values in variables
4. Print each value with:
   - Data type
   - Memory address
5. Calculate birth year using the formula:

```python
birth_year = 2026 - age
```

6. Display a goodbye message

---

## How to Run the Program
1. Install Python 3 on your computer.
2. Save the Python file.
3. Open terminal or command prompt.
4. Run the program using:

```bash
python filename.py
```

---

## Example Output
```text
Welcome to the Interactive Personal Data Collector!

Enter your name: John
Enter your age: 20
Enter your height: 5.8
Enter your favorite number: 7

Name: John (Type: <class 'str'> , Memory Address: 123456)
Age: 20 (Type: <class 'int'> , Memory Address: 654321)
Height: 5.8 (Type: <class 'float'> , Memory Address: 789012)
Favorite Number: 7 (Type: <class 'int'> , Memory Address: 345678)

Your birth year is: 2006

Thank you for using the Personal Data Collector. Goodbye!
```

---

## Learning Objectives
This project helps beginners understand:
- User input in Python
- Variable declaration
- Type conversion
- Data types
- Output formatting
- Basic arithmetic operations
- Using the `id()` function

---

## Author
Submitted as part of a Fundamental Programming assignment.

