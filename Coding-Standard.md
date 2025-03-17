# Coding Standards: PEP 8 (Python)
## Naming Conventions:

### Variable Name:

Variable names should be in lowercase. For multiple words, use snake_case.

**Example:**
```
price_of_tea_in_china = 10
my_name = "John"
```
For Boolean variables, prefix with is_, has_, or have_ (if applicable).

**Example:**
```
is_student = True
has_license = False
```
### Constants Name:

Constants should be in uppercase, with underscores separating words.

**Example:**
```
MAX_OVERFLOW = 100
```
TOTAL = 50

### Method Name:

Method names should be in lowercase with words separated by underscores (snake_case).

**Example:**
```
def calculate_total_price():
```
### Package and Module Names:

Package and module names should be short, lowercase, and use underscores if necessary.

**Example:**
```
import my_module
from my_package import utils
```
### Class Name:

Class names should use PascalCase.

**Example:**
```
class MyClass:
```
### Exception Names:

Exceptions should use PascalCase and end with Error if they represent an error.

**Example:**
```
class InvalidInputError(Exception):
```

## Others:
### Indentation:

Use 4 spaces per indentation level.

**Example:**
```
if (this_is_one_thing and
    that_is_another_thing): 
    do_something()
```
### Maximum Line Length:
Limit lines to 79 characters for code and 72 characters for docstrings and comments.

Use parentheses or backslashes for line continuation.

### Blank Lines:
Use two blank lines to separate top-level functions and classes.

Use one blank line to separate methods within a class.

Use blank lines sparingly within functions to indicate logical sections.

### Imports:
Group imports in the following order:

Standard library imports.

Third-party library imports.

Local application/library imports.

Separate each group with a blank line.

**Example:**
```
import os
import sys

from third_party import library

from my_package import my_module
import os
import sys

from third_party import library

from my_package import my_module
```
### Whitespace:
Use a single space around operators and after commas.

**Example:**
```
x = 5 + 10
my_list = [1, 2, 3]
Avoid extra spaces inside parentheses, brackets, or braces.

#Correct:
my_function(arg1, arg2)

#Incorrect:
my_function( arg1, arg2 )
Avoid trailing whitespace at the end of lines.
```
Comments
Use inline comments sparingly and only when necessary.

Write docstrings for modules, classes, and functions.

**Example:**
```
def my_function():
    """This is a docstring explaining the function's purpose."""
    pass
```