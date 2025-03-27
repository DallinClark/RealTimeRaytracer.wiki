# **Naming Conventions**

**Classes**
* Use PascalCase for class names (e.g., MyClass, PersonManager)
        The class name should clearly describe the purpose of the class
* Functions/Methods:
        Use camelCase for function and method names (e.g., calculateTotal(), getData())
* Variables:
        Use camelCase for variable names (e.g., userName, totalAmount)
        For loop indices or short-term variables, use concise names like i, j, temp, index
        Avoid single-letter variable names except in small, local scopes (e.g., i, j, k in loops)
* Constants:
        Use UPPER_SNAKE_CASE for constants (e.g., MAX_SIZE, PI_VALUE)

* Member Variables (class members):
        Use _ as a suffix (e.g., totalAmount_, userName_)

**Enumerations**
        Use PascalCase for enum names (e.g., ColorType, DirectionType)
        Use UPPER_SNAKE_CASE for the enum values (e.g., RED, GREEN, UP, DOWN)

# **Filed**
        Use lowercase with underscores to separate words (e.g., my_class.cpp, person_manager.h)
        Header files should match the class or module name they represent (e.g., person_manager.h for the PersonManager class)

**Header Files:**
* Should have "#pragma once" at the top of the file
* Should end in .h
* Should not have function definitions longer then one line
* First function defined should be constructor
* Functions should be grouped in a logical order
* Use const correctness for function parameters and return types where appropriate

**Source Files:**
* Should end in .cpp
* Should include the .h file at the top
* Implement functions in the order they are declared in the header file
