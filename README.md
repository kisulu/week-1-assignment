# Instructions for `week-1-assignment`

## Overview

This project is a simple Python script (`calc.py`) that performs basic arithmetic operations based on user input. It includes functionality for:

- Greeting the user.
- Accepting two numbers as input.
- Performing addition, subtraction, multiplication, and division.

## Key Patterns and Conventions

1. **User Input Handling**:

   - The script uses `input()` to collect user data.
   - Ensure inputs are validated where necessary (e.g., division by zero).

2. **Arithmetic Operations**:

   - Basic operations are performed directly using Python's arithmetic operators (`+`, `-`, `*`, `/`).
   - Division includes a check to prevent division by zero.

3. **Output Formatting**:
   - Results are displayed using formatted strings (`f"{num1} + {num2} = {num1 + num2}"`).

## Developer Workflows

- **Execution**:
  Run the script directly using Python:

  ```bash
  python calc.py
  ```

## Project-Specific Notes

- The script is standalone and does not rely on external libraries or dependencies.
- Future enhancements could include:
  - Adding more operations (e.g., exponentiation, modulus).
  - Improving input validation.
  - Structuring the code into functions for better modularity.
