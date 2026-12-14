# Student Management System using Python

## Project Overview

The Student Management System is a Python-based application that helps users manage student details, marks, and grades.

The application allows users to enter student names and marks, automatically calculate grades, identify the class topper, calculate the class average, and store student records in an Excel file.

It also generates a text file containing student results.

## Technologies Used

- Python
- Object-Oriented Programming (OOP)
- OpenPyXL
- Excel (.xlsx)
- File Handling

## Features

- Add student names and marks.
- Validate student names and marks.
- Calculate grades automatically.
- Display student results.
- Calculate class average.
- Identify the class topper.
- Save student details in an Excel file.
- Generate a results text file.
- Load previously saved student records.
- Handle invalid inputs and file errors.

## Grade Calculation

| Marks | Grade |
|---|---|
| 90–100 | A |
| 75–89 | B |
| 50–74 | C |
| Below 50 | Needs improvement |

## Project Structure

```text
Student-Management-System/
│
├── main.py
├── students.xlsx
├── results.txt
└── README.md
```

## Installation

### Step 1: Install Python

Download and install Python on your computer.

### Step 2: Install Required Library

Open the terminal and execute:

```bash
pip install openpyxl
```

### Step 3: Run the Project

Execute the Python file:

```bash
python main.py
```

## How It Works

1. The program loads existing student records from `students.xlsx`.
2. The user enters student names and marks.
3. The program validates the entered information.
4. It calculates grades automatically.
5. The program displays all student records.
6. It calculates the class average.
7. It identifies the student with the highest marks.
8. It saves the results in `results.txt`.
9. It stores all student records in `students.xlsx`.

## Sample Input

```text
Enter student name (or 'done' to finish): Arun
Enter marks (0-100): 95

Student added.

Enter student name (or 'done' to finish): Priya
Enter marks (0-100): 80

Student added.

Enter student name (or 'done' to finish): Ravi
Enter marks (0-100): 45

Student added.

Enter student name (or 'done' to finish): done
```

## Sample Output

```text
--- Results ---

Arun: 95.0 marks, Grade: A
Priya: 80.0 marks, Grade: B
Ravi: 45.0 marks, Grade: Needs improvement

Class average: 73.33
Topper: Arun (95.0 marks)

Results saved to results.txt
Saved to students.xlsx
```

## File Storage

### students.xlsx

Stores student information in Excel format:

| Name | Marks | Grade |
|---|---:|---|
| Arun | 95 | A |
| Priya | 80 | B |
| Ravi | 45 | Needs improvement |

### results.txt

Stores student results in text format:

```text
Arun, 95.0, A
Priya, 80.0, B
Ravi, 45.0, Needs improvement
```

## Python Concepts Used

- Classes and Objects
- Constructors (`__init__`)
- Encapsulation
- Conditional Statements
- Functions
- Lists
- Lambda Functions
- Exception Handling
- File Handling
- Excel File Operations
- List Comprehension and Generator Expressions

## Future Enhancements

- Add student search functionality.
- Update and delete student records.
- Create a graphical user interface (GUI).
- Generate student performance reports.
- Add database integration using MySQL or SQLite.

## Author

Developed using Python as a Student Management System project.
