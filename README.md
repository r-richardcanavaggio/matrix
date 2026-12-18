*This project has been created as part of the 42 advanced curriculum by rrichard*

# matrix

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue?logo=cplusplus)

## Description

Matrix is a hand-written C++20 linear algebra library implementing matrices, vectors, and numerical solvers with support for both real and complex scalar fields. No external mathematical libraries were allowed for any computation. The library features custom Gauss-Jordan elimination with partial pivoting, matrix inversion, determinant calculation, and hardware-accelerated arithmetic.

## Instructions

**Requirements:** C++20 compiler

Each exercise comes with an ex*.cpp testing the exercise implementation.

### Build with Make
```bash
make        # builds every ex*.cpp (-Wall -Wextra -Werror -std=c++20)
make clean  # removes object files
make fclean # removes objects and binary
make re     # full rebuild
```

### Run & Test
```bash
./bin/ex00  # or any ex00 - ex14
```

## Resources

### Docs
https://en.cppreference.com/

### Youtube 

The one and only 3blue1brown, nothing else was needed
https://youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&si=niS9o-WhawDYavrb

### AI USAGE

AI was used to generate tests for every exercise.

## Technical choices

Since the library is templated, I was curious to understand C++20 Concepts. The idea was to limit the construction of Vector and Matrix to only arithmetic types. Though the idea was very mathematically pure, it limits the use of the library to external usage, such as a matrix of a custom type that has its arithmetic operators overloaded, or something like that.

## Example 
```text
Linear Combination of u1 = [1, 0, 0], u2 = [0, 1, 0], u3 = [0, 0, 1] with 10, -2, 0.5 respectively.
[10.0]
[-2.0]
[0.5]
```