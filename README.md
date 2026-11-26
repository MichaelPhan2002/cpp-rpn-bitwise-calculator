# C++ RPN Bitwise Calculator

A Reverse Polish Notation (RPN) calculator implemented in C++ using a stack of 16-bit unsigned integers. The calculator supports stack operations, bitwise logic, shifts, and manual bit-level addition with overflow detection.

## Features

- Push values onto an RPN stack
- Clear, pop, and inspect the top of the stack
- Bitwise AND and OR
- Left and right bit shifts
- 16-bit addition implemented at the bit level
- Carry and overflow detection
- Restores the previous stack state when an addition overflows
- CSV-driven test harness for repeatable verification

## Technologies and Concepts

- C++17
- `std::stack`
- Bitwise operators
- Binary arithmetic
- 16-bit unsigned integers (`uint16_t`)
- File I/O and CSV parsing
- Defensive stack handling
- Automated test cases

## Project Structure

```text
cpp-rpn-bitwise-calculator/
├── data/
│   └── rpn-input.csv
├── src/
│   └── main.cpp
├── .gitignore
└── README.md
```

## Build and Run

From the repository root:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o rpn-calculator
./rpn-calculator
```

On Windows with MinGW, run:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o rpn-calculator.exe
rpn-calculator.exe
```

The program reads its test cases from `data/rpn-input.csv`.

## Verification

The included test harness covers stack operations, shifts, bitwise operations, normal addition, overflow handling, and multi-step calculations.

Current result:

```text
SUCCESS 35/35 passed
```

## What I Worked On

My implementation focused on the calculator logic inside `rpn_calc`, including:

- Stack-based command processing
- Bitwise AND/OR and shift operations
- Manual 16-bit addition using XOR/carry logic
- Overflow detection
- Preserving the stack when an overflowing addition is rejected

I also made the project portable for GitHub by replacing the original machine-specific CSV path with a repository-relative path.
