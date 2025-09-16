#  Functions & Modules in Python Tasks

This project contains two independent Python scripts designed to showcase fundamental programming concepts. Each script focuses on a specific task, involving mathematical calculations, user input, functions, and error handling.

## Table of Contents

1.  Task 1: Factorial Calculator]
2.  Task 2: Math Module Calculator

---

## Task 1: Factorial Calculator

**Filename:** `Calculate_Factorial.ipynb`

### Functionality

This script calculates the factorial of a given non-negative integer. The factorial of a number `n` (denoted as `n!`) is the product of all positive integers up to `n`. The program prompts the user to enter a number, computes its factorial using a dedicated function, and displays the result.

### Key Features

-   **User Input**: Interactively asks the user to provide a whole number.
-   **Dedicated Function**: A function named `factorial(n)` encapsulates the calculation logic, making the code modular and reusable.
-   **Iterative Calculation**: Uses a `for` loop to compute the factorial, which is efficient and easy to understand.
-   **Input Validation**: A `try-except` block handles `ValueError`, ensuring the program does not crash if the user enters non-numeric text.
-   **Mathematical Domain Handling**:
    -   Correctly identifies that the factorial of `0` is `1`.
    -   Provides an informative message for negative numbers, as factorial is not defined for them.





## Task 2: Math Module Calculator

**Filename:** `Math_Module.ipynb`

### Functionality

This script demonstrates the use of Python's built-in `math` module to perform several common mathematical operations. The program asks the user for a number and then calculates its square root, natural logarithm, and sine value.

### Key Features

-   **Standard Library Usage**: Imports and utilizes the powerful `math` module, a core part of Python's standard library.
-   **User Input**: Prompts the user to enter a number, which can be an integer or a floating-point (decimal) value.
-   **Multiple Calculations**: Performs three distinct calculations on the input number:
    -   **Square Root**: `math.sqrt()`
    -   **Natural Logarithm (base e)**: `math.log()`
    -   **Sine**: `math.sin()` (assumes the input number is in radians).
-   **Robust Error Handling**:
    -   Uses a `try-except` block to catch `ValueError` if the input is not a valid number.
    -   Includes specific checks for mathematical domain errors before performing calculations (e.g., preventing square roots of negative numbers).

### How to Run

1.  Open your terminal or command prompt.
2.  Navigate to the directory where the file is saved.
3.  Execute the script with the following command:
    ```bash
    python math_module_calculator.py
    ```

### Example Usage

**Valid Positive Number:**
```
Please enter a number for calculations: 25
------------------------------
Calculations for the number: 25.0
------------------------------
Square root: 5.0
Natural logarithm (base e): 3.2188758248682006
Sine (treating 25.0 as radians): -0.13235175009777142
```

**Valid Negative Number (to show domain handling):**
```
Please enter a number for calculations: -9
------------------------------
Calculations for the number: -9.0
------------------------------
Square root: Not defined for negative numbers.
Natural logarithm: Not defined for zero or negative numbers.
Sine (treating -9.0 as radians): -0.4121184852417566
```
