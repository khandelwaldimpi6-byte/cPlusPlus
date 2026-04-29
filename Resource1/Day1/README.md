# Day 1: Introduction to Programming and C++ Setup

Date: [April 29, 2026]

This day covers basics of programming, why C++, and essential tools like VS Code and g++.

## 1. Programming
**Definition**: Programming is the process of writing structured instructions (code) that a computer can execute to perform specific tasks or solve problems.

**Key Points**:
- Converts human logic into machine-executable instructions.
- Involves problem-solving, algorithms, and data structures.
- Written in programming languages like C++, Java, and Python.

**Example**:
```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello World";
    return 0;
}
```

## 2. Why C++
**Definition**: C++ is a compiled, high-performance programming language used for system-level and performance-critical applications.

**Key Points**:
- Compiled for faster execution.
- Provides low-level control over memory (e.g., pointers).
- Supports procedural and object-oriented programming.
- Widely used in competitive programming, game development, and system software.

**Example**:
```cpp
int a = 10;
int* ptr = &a;  // Direct memory access
```

## 3. VS Code
**Definition**: Visual Studio Code is a lightweight code editor for writing, editing, and managing source code.

**Key Points**:
- Supports multiple languages via extensions.
- Includes a built-in terminal and debugger.
- Offers Git integration and a customizable environment.

**Example**: Install the C++ extension, write a `.cpp` file, and run it via the terminal.

## 4. g++
**Definition**: g++ is a C++ compiler that converts source code into machine-executable binary.

**Key Points**:
- Part of the GNU Compiler Collection (GCC).
- Converts `.cpp` files into executables (e.g., `.exe` on Windows, `a.out` on Linux/macOS).

**Example**:
```
g++ main.cpp -o app
./app
```

## Notes
- This is part of my C++ learning journey. Check the main repo README for more days.
