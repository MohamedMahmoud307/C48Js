

# C48Js

A simple calculator function implemented in **JavaScript** that supports basic arithmetic operations with built-in error handling.



## Features

* **Addition (`+`)**: Adds two numbers.
* **Subtraction (`-`)**: Subtracts the second number from the first.
* **Multiplication (`*`)**: Multiplies two numbers.
* **Division (`/`)**: Divides the first number by the second, with built-in validation to prevent division by zero.
* **Error Handling**: Returns an `"Invalid operation"` message for unsupported operators.



## Code Overview

The core logic uses a `switch` statement to evaluate the requested operation:

```javascript
function calculator(a, b, operation) {
    switch (operation) {
        case "+":
            return a + b;
        case "-":
            return a - b;
        case "*":
            return a * b;
        case "/":
            return b !== 0 ? a / b : "Cannot divide by zero";
        default:
            return "Invalid operation";
    }
}



## Example Usage

You can test the calculator using the provided `console.log` examples:

```javascript
console.log(calculator(20, 5, "+")); // Output: 25
console.log(calculator(20, 5, "-")); // Output: 15
console.log(calculator(20, 5, "*")); // Output: 100
console.log(calculator(20, 5, "/")); // Output: 4




## How to Run

1. Ensure you have [Node.js](https://nodejs.org/) installed on your machine.
2. Clone this repository:
```bash
git clone https://github.com/MohamedMahmoud307/C48Js.git



3. Navigate to the project directory and run the script:
```bash
node index.js

