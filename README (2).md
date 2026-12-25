# Custom String Class in C++

## Project Overview

This mini project implements a user-defined `String` class in C++. It
demonstrates how string operations can be implemented manually using
dynamic memory allocation, constructors, destructors, operator
overloading, and friend functions.

The project is intended to help understand how a basic string class
works internally rather than relying entirely on the built-in C++ string
class.

## Concepts Used

-   Classes and objects
-   Dynamic memory allocation using `new` and `delete[]`
-   Default, parameterized, and copy constructors
-   Destructor
-   Copy assignment operator
-   Operator overloading
-   Friend functions
-   Input and output stream operator overloading
-   Character arrays and null-terminated strings
-   String comparison and manipulation

## Features

### 1. Constructors and Destructor

The `String` class provides: - A default constructor - A parameterized
constructor that initializes a string from a C-style string - A copy
constructor - A destructor to release dynamically allocated memory

### 2. Operator Overloading

The project overloads the following operators:

  Operator               Purpose
  ---------------------- ---------------------------------------------------------
  `=`                    Assign one string to another or assign a C-style string
  `+`                    Concatenate two `String` objects
  `[]`                   Access or modify a character by index
  `<<`                   Display a `String` object
  `>>`                   Read input into a `String` object
  `==` and `!=`          Check whether two strings are equal or different
  `<`, `>`, `<=`, `>=`   Compare strings lexicographically

### 3. String Functions

The project implements custom string functions, including:

  Function      Purpose
  ------------- ------------------------------------------------
  `Strlen()`    Find the length of a string
  `Strcpy()`    Copy one string into another
  `Strncpy()`   Copy a specified number of characters
  `Strcmp()`    Compare two strings
  `Strncmp()`   Compare up to a specified number of characters
  `Strcat()`    Concatenate two strings
  `Strncat()`   Append a specified number of characters
  `Strupr()`    Convert lowercase letters to uppercase
  `Strlwr()`    Convert uppercase letters to lowercase
  `Strchr()`    Find the first occurrence of a character
  `Strrchr()`   Find the last occurrence of a character
  `Strstr()`    Find a substring

## Source File

-   `Cpp_mini_Project.cpp` --- contains the `String` class, operator
    implementations, custom string functions, and the `main()` function.

## Compilation and Execution

Using GCC/G++ on Linux or Ubuntu:

``` bash
g++ Cpp_mini_Project.cpp -o string_project
./string_project
```

Make sure the required standard C/C++ headers are included if your
compiler reports errors for file or memory-management functions.

## Example

The current `main()` function:

1.  Creates three `String` objects.
2.  Reads two strings.
3.  Concatenates and displays them.
4.  Checks whether the two strings are different.
5.  Assigns one string to another.
6.  Displays the copied string.
7.  Prints the length of the copied string.

## Learning Outcomes

After studying this project, you can understand:

-   How a class manages dynamically allocated character memory.
-   How constructors and destructors manage an object's lifetime.
-   How operator overloading makes user-defined objects easier to use.
-   How friend functions access private class members.
-   How common string operations can be implemented using character
    arrays.

## Note

This is an educational mini project. Review memory handling, input
handling, and boundary conditions before using it as a production-ready
string library.
