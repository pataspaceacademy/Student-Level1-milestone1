Here’s a **fully elaborated, student-ready assignment guide** for:

---

# LEVEL 1 – MILESTONE 1 ASSIGNMENT

## Modernized Calculator (ES6 Focus)

---

## Objective

Build a **simple JavaScript calculator** that demonstrates your understanding of:

* let and const
* Data types
* Basic operators (+, -, *, /)
* Template literals (REQUIRED)

This assignment is about **writing clean, modern ES6 code**, not just making it work.

---

## What You Must Build

A calculator that:

1. Takes **two numbers as input**
2. Performs basic operations:

   * Addition
   * Subtraction
   * Multiplication
   * Division
3. Displays results using **template literals**

---

## Minimum Requirements (To Pass)

Your calculator must:

### 1. Use ES6 Variable Declarations

* Use const for values that don’t change
* Use let only when necessary
* Do NOT use var

---

### 2. Handle Data Types Properly

* Inputs must be treated as numbers
* Convert strings to numbers if needed

Example:

* "5" → 5

---

### 3. Use Basic Operators

You must implement:

* +
* *
* *
* /

---

### 4. Use Template Literals (MANDATORY)

All outputs must follow this format:

Example:

```
The sum of 5 and 3 is 8
```

NOT:

```
5 + 3 = 8
```

---

### 5. Output All Operations

Your program should display ALL results, not just one.

Example output:

```
The sum of 5 and 3 is 8  
The difference of 5 and 3 is 2  
The product of 5 and 3 is 15  
The division of 5 and 3 is 1.67
```

---

## Input Options (Choose ONE)

### Option A: Browser Prompt

```
prompt("Enter first number")
```

### Option B: Hardcoded Values (Beginner Friendly)

```
const num1 = 5;
const num2 = 3;
```

### Option C (Bonus): HTML Input Fields

---

## Bonus Features (For Full Marks / Distinction)

To score higher, include at least 2 of these:

### 1. Division Error Handling

* Prevent division by zero

Example:

```
Cannot divide by zero
```

---

### 2. Clean Function Usage

Break logic into functions:

```
const add = (a, b) => a + b;
```

---

### 3. Decimal Formatting

Limit division to 2 decimal places:

```
1.67 instead of 1.666666
```

---

### 4. User-Friendly Output

Make output readable and clean

---

### 5. Extra Operation (Optional)

* Modulus (%)
* Power (**)

---

## Project Structure (Required)

```
/level-1/milestone-1/
  calculator.js
  README.md
```

---

## README.md (MANDATORY)

Students must include:

```
# Modern Calculator

## Description
A simple ES6 calculator that performs basic arithmetic operations.

## Features
- Addition
- Subtraction
- Multiplication
- Division

## Concepts Used
- let & const
- Template literals
- Operators

## How to Run
- Open in browser OR run using Node
```

---

## Submission Rules (STRICT)

* Submit via Pull Request
* Must include:

  * Working code
  * README.md
  * Quiz proof (≥70%)

---

## Grading Rubric (How to Score Full Marks)

| Criteria                                 | Marks |
| ---------------------------------------- | ----- |
| Correct functionality                    | 30%   |
| ES6 usage (let/const, template literals) | 25%   |
| Code readability & structure             | 20%   |
| Proper data handling                     | 15%   |
| README & documentation                   | 10%   |

---

## Example (Reference-Level Code)

Students should aim for something like this:

```
const num1 = 5;
const num2 = 3;

const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => b !== 0 ? (a / b).toFixed(2) : "Cannot divide by zero";

console.log(`The sum of ${num1} and ${num2} is ${add(num1, num2)}`);
console.log(`The difference of ${num1} and ${num2} is ${subtract(num1, num2)}`);
console.log(`The product of ${num1} and ${num2} is ${multiply(num1, num2)}`);
console.log(`The division of ${num1} and ${num2} is ${divide(num1, num2)}`);
```

---

## Common Mistakes (Avoid These)

* Using var
* Not using template literals
* Hardcoding results instead of calculating
* Not handling division by zero
* Messy or unreadable code

---

## What Success Looks Like

A student who scores full marks:

* Writes clean ES6 code
* Uses functions properly
* Produces readable output
* Structures files correctly
* Thinks like a developer, not just a coder

---
