*This project has been created as part of the 42 advanced curriculum by rrichard*

# matrix

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue?logo=cplusplus)

## Description

Matrix is a hand-written header-only C++20 linear algebra library implementing matrices, vectors, and numerical solvers with support for both real and complex scalar fields. No external mathematical libraries was allowed for any computation. The library features custom Gauss-Jordan elimination with partial pivoting, matrix inversion, determinant calculation, and hardware-accelerated arithmetic.

## Instructions

**Requirements:** C++20 compiler

We're only building the tests since the repo is header-only. Tests aren't very exhaustive, you're free to test the library yourself.

### Build with Make
```bash
make        # builds ./computorv2 (-Wall -Wextra -Werror -std=c++20)
make clean  # removes object files
make fclean # removes objects and binary
make re     # full rebuild
```

