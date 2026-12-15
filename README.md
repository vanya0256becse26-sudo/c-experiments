# C Programming Practicals (Experiments 1 – 25)

A structured collection of 25 C programming lab experiments (32 programs including multi-part exercises). Each folder contains exactly two files:
- The C source code file (`pr*.c`)
- A `details.txt` file containing the aim, concepts used, working explanation, and sample input/output

## Experiments Index

| Folder | Source File | Topic |
| --- | --- | --- |
| `experiment 1` | `pr1.c` | Compiler Setup & Hello, World! |
| `experiment 2` | `pr2.c` | Single-line & Multi-line Comments |
| `experiment 3` | `pr3.c` | Preprocessor Macros (`#define`) |
| `experiment 4` | `pr4.c` | Student Details Input & Output |
| `experiment 5` | `pr5.c` | Variables & `const` Constant |
| `experiment 6` | `pr6.c` | Data Types, `sizeof`, and Basic Arithmetic |
| `experiment 7` | `pr7.c` | Arithmetic, Relational, Logical, Assignment, Inc/Dec & Bitwise Operators |
| `experiment 8` | `pr8.c` | Ternary Operator & Explicit Type Casting |
| `experiment 9` | `pr9.c` | Mathematical Expressions (`<math.h>`) |
| `experiment 10` | `pr10.c` | Student Grading (`if-else` Ladder & `switch-case`) |
| `experiment 11` | `pr11.c` | Sum of First N Natural Numbers (`while` Loop) |
| `experiment 12` | `pr12.c` | Armstrong Number Check |
| `experiment 13` | `pr13.c` | Count Digits & Reverse a Number |
| `experiment 14` | `pr14.c` | Fibonacci Series (`while` Loop) |
| `experiment 15a` | `pr15a.c` | Vowel or Consonant Check (`switch-case`) |
| `experiment 15b` | `pr15b.c` | Positive, Negative, or Zero (`switch-case`) |
| `experiment 16a` | `pr16a.c` | Right-Angled Triangle Star Pattern |
| `experiment 16b` | `pr16b.c` | Inverted Right-Angled Triangle Star Pattern |
| `experiment 17` | `pr17.c` | 6 x 6 Multiplication Grid |
| `experiment 18a` | `pr18a.c` | First 10 Fibonacci Terms (`for` Loop) |
| `experiment 18b` | `pr18b.c` | Sum of Even Numbers up to N |
| `experiment 18c` | `pr18c.c` | Jump Statements (`break`, `continue`, `goto`) |
| `experiment 19` | `pr19.c` | Prime Numbers in a Range Using Function |
| `experiment 20a` | `pr20a.c` | Factorial Using Function |
| `experiment 20b` | `pr20b.c` | Prime Check Using Function |
| `experiment 20c` | `pr20c.c` | Swap Two Numbers Using Pointers |
| `experiment 21` | `pr21.c` | Storage Classes (`auto`, `static`, `register`, `extern`) |
| `experiment 22a` | `pr22a.c` | Student Marks Analysis (1D Array) |
| `experiment 22b` | `pr22b.c` | Matrix Addition (2D Arrays) |
| `experiment 23` | `pr23.c` | Find Duplicate Elements in an Array |
| `experiment 24` | `pr24.c` | Matrix Multiplication (2D Arrays) |
| `experiment 25` | `pr25.c` | Transpose of a Matrix |
| `experiment 26` | `pr26.c` |Structure for Student Details (Array of Structures) |
| `experiment 27` | `pr27.c` | Add Two Distances in Inch & Feet Using Structures |
| `experiment 28` | `pr28.c` | Add Two Complex Numbers Using Structures |
| `experiment 29` | `pr29.c` | Store Information of Five Employees (Array of Structure & Array within Structure) |
| `experiment 30` | `pr30.c` | Menu Driven Program for String Functions (`strlen`, `strcat`, `strcpy`, `strcmp`, `strrev`) |

## How to Compile and Run

Inside any experiment folder (for example `experiment 4`):

```bash
gcc pr4.c -o pr4
./pr4
```

For `experiment 9` (uses `<math.h>`), link the math library if needed:

```bash
gcc pr9.c -lm -o pr9
```

## Git Initialization

If Git is not yet initialized in this directory:

```bash
git init
git add .
git commit -m "Add C programming experiments 1 to 25"
```
