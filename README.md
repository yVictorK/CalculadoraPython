# Simple Calculator (Python)

A simple **command-line calculator** developed in **Python** that allows users to perform basic arithmetic operations.

The program provides an interactive menu where the user can choose between **addition, subtraction, multiplication, and division**, enter two numbers, and immediately see the result of the selected operation.

This project was created as a **beginner programming exercise** to practice fundamental Python concepts such as loops, conditional statements, and user input handling.

## Tech Stack

* Python
* Standard Python libraries
* Command-line interface (CLI)

## About

This project implements a **menu-based calculator** that runs directly in the terminal. The program continuously prompts the user to choose an operation until they decide to exit.

After selecting an operation, the user enters two numeric values and the calculator performs the corresponding mathematical calculation.

The application also includes simple **input validation**, ensuring that the user selects valid options and preventing invalid operations such as division by zero.

The goal of the project is to demonstrate how basic programming structures can be combined to build a functional interactive program.

## Features

The calculator supports the following operations:

* Addition
* Subtraction
* Multiplication
* Division
* Exit option to close the program

Additional functionality includes:

* Continuous execution using a loop
* Validation for invalid menu options
* Protection against division by zero
* Clear user interaction through terminal prompts

## Program Flow

The calculator operates using a loop that repeatedly displays a menu with available operations.

The user can:

1. Choose an operation from the menu.
2. Enter two numbers.
3. Receive the result of the calculation.
4. Continue using the calculator or exit the program.

If the user enters an invalid option, the program prompts them to try again.

If a division by zero is attempted, the program detects the issue and requests a new input instead of crashing.

## Learning Goals

This project was created to practice fundamental programming concepts in Python, including:

* Conditional statements (`if`, `elif`, `else`)
* Loops (`while`)
* User input handling with `input()`
* Numeric type conversion using `float`
* Basic error prevention in user-driven programs

These concepts form the foundation for building more complex Python applications.

## Running the Project

To run the calculator locally, make sure **Python is installed** on your system.

Clone the repository:

```bash
# Clone the repository
git clone https://github.com/yVictorK/CalculadoraPython.git
```

Enter the project directory:

```bash
cd CalculadoraPython
```

Run the program:

```bash
python desafio_calculadora.py
```

The calculator will start in the terminal and display the available operations.

## Educational Context

This project was developed as a **programming exercise** to reinforce basic Python programming skills and to demonstrate how simple logic structures can be used to build interactive command-line tools.

## Author

Victor Kossmann
