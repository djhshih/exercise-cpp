# Programming Exercises

## Debugging Problem ##
 
The code in `pearson_problem.cpp` compiles successfully with
 
    g++ -o pearson pearson_problem.cpp
 
However, the unit tests fail during runtime:
 
    ./pearson

    Assertion failed: (std::abs(numeric::correlation(x, n, z, n)) - (-1.0)
    < tolerance), function main, file pearson_problem.cpp, line 106.
 
Find and correct 7 logical errors in `pearson_problem.cpp`.

Submit the output of `git diff`.


## Code Comprehension ##

Review the code in `numeric.hpp` and explain your answers to the following 
questions:

1. What is the worse-case time and space complexities of the following function?

    ```c++
    template <typename T> inline double mad(T* xs, size_t n)
    ```

2. What is the average-case time complexity of the following function?

    ```c++
    template <typename T> inline double median(T* xs, size_t n)
    ```


## Problem Solving ##

Implement a function for each of the following:

1. To convert a column-major dense matrix to a lower triangular matrix, supporting efficient retrieval of each diagonal slice of the matrix: main diagonal slice, first off-diagonal slice, second off diagonal slice, etc.
2. To write the lower triangular matrix to a binary file as a vector with appropriate metadata for reconstruction.
3. To read the lower triangular matrix from the binary file.
