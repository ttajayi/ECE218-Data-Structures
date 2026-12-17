# ECE 218 — Data Structures

A collection of C++ programming projects developed as part of **ECE 218: Data Structures** at the University of Miami.

This repository demonstrates the implementation and application of fundamental data structures, algorithms, and object-oriented programming concepts through projects involving stack-based calculations, virtual machine execution, arbitrary-precision arithmetic, and binary search trees.

The projects explore how data can be organized, manipulated, and processed efficiently while emphasizing recursive algorithms, dynamic memory management, linked data structures, and low-level computation.

## Projects

| Project | Description | Key Concepts |
|---|---|---|
| [Project 1 — Reverse Polish Notation Calculator](Project%201%20%E2%80%93%20Reverse%20Polish%20Notation%20Calculator) | A stack-based calculator that evaluates postfix expressions, supports arithmetic and mathematical functions, and allows users to store and retrieve variables. | Stacks, Expression Evaluation, Vectors, Input Parsing |
| [Project 2 — Virtual Machine and Assembler](Project%202%20%E2%80%93%20Virtual%20Machine%20and%20Assembler) | A two-pass assembler and virtual machine that translates custom assembly instructions into encoded instructions and executes them using simulated registers and memory. | Assembly Language, Virtual Machines, Memory Management, Instruction Processing |
| [Project 3 — Super Calculator](Project%203%20%E2%80%93%20Super%20Calculator) | An arbitrary-precision integer calculator that represents large numbers using linked lists and implements arithmetic operations without relying on standard integer size limitations. | Linked Lists, Dynamic Memory, Operator Algorithms, Arbitrary-Precision Arithmetic |
| [Project 4 — Binary Search Tree Person Records](Project%204%20%E2%80%93%20Binary%20Search%20Tree%20Person%20Records) | A binary search tree that organizes personal records, supports name-based searches, identifies the oldest person, and saves records to a text file. | Binary Search Trees, Recursion, Tree Traversal, File I/O |

## Technologies and Concepts

**Programming Language**
- C++

**Development Environments**
- Microsoft Visual Studio
- Linux Terminal
- PuTTY (SSH)
- GNU C++ Compiler (g++)

**Data Structures**
- Stacks
- Vectors
- Linked Lists
- Binary Search Trees
- Registers and Simulated Memory

**Programming Concepts**
- Object-Oriented Programming
- Recursive Algorithms
- Dynamic Memory Allocation
- Pointers and Memory Management
- File Input/Output
- Expression Parsing and Evaluation
- Arbitrary-Precision Arithmetic
- Instruction Encoding and Execution

## Project Highlights

### Project 1 — Reverse Polish Notation Calculator

Implements a stack-based calculator that evaluates mathematical expressions written in postfix notation.

The program supports arithmetic operations, exponentiation, mathematical functions, and user-defined variables while providing error handling for invalid expressions.

### Project 2 — Virtual Machine and Assembler

Implements a two-pass assembler and virtual machine in C++.

The assembler processes custom assembly-language programs, resolves instruction addresses, and produces encoded instructions. The virtual machine then executes these instructions through simulated registers, memory, and control-flow operations.

The complete implementation, assembly examples, and documentation are maintained in a separate repository.

**[View the Full Virtual Machine & Assembler Repository](https://github.com/ttajayi/Virtual-Machine-and-Assembler)**

### Project 3 — Super Calculator

Implements a custom arbitrary-precision integer class using dynamically allocated linked lists.

The program supports addition, subtraction, multiplication, division, and factorial calculations for integers that can exceed the limits of standard built-in integer types.

### Project 4 — Binary Search Tree Person Records

Implements a binary search tree for storing and organizing personal records.

The program uses recursive insertion, searching, and traversal operations to count matching names, identify the oldest individual, and save records to an external text file.

## Repository Organization

Each project directory contains its corresponding C++ source code and supporting documentation or sample test outputs.

The Virtual Machine & Assembler project is maintained in a dedicated GitHub repository and linked here to avoid duplicating its source code and documentation.
