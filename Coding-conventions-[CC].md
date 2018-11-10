```diff



- If you want a pull request to be accepted then be sure to read this




```
***
# ToC
1. [Type hints in Python](#Type-hints-in-Python)
    1. [How type hint Attributes or Variables](#How-type-hint-Attributes-or-Variables)
        1. [Built-in types](#Built-in-types)
        1. [Collections](#Collections)
        1. [Maps](#Maps)
        1. [Tuples](#Tuples)
        1. [Potential None / Null / Nill](#potential-none--null--nill)
    1. [How type hint methods](#how-to-document-in-python)
        1. [Standard hinting](#type-hints-in-python)
    1. [Class hinting](#Class-hinting)  
1. [How to document in Python](#How-to-document-in-Python)  
    1. [Document classes](#Document-classes)  
    1. [Document methods](#Document-methods)  
    1. [Document the module](#Document-methods)   
1. [Naming conventions](#Naming-conventions)
    1. [General](#General)
        1. [Naming](#Naming)
# Type hints in Python
Type hints along a good documentation makes it easier to understand what is going on.
Also it makes the life of a programmer easier.

## How type hint Attributes or Variables
***You don't need to initialize a variable to annotate it*** \

### Built-in types
For simple built-in types, just use the name of the type
```python
x: int = 1
x: float = 1.0
x: bool = True
x: str = "test"
x: bytes = b"test"
```
*The following should only be used for own Types*
```python
x = MyType() # type: MyType
```
### Collections
For collections, the name of the type is capitalized, and the name of the type inside the collection is in brackets.
```python
x: List[int] = [1]
x: Set[int] = {6, 7}
```

*The following should only be used for own Types*
```python
x = [MyType()] # type: List[MyType]
```

### Maps
For mappings, we need the types of both keys and values.
```python
x: Dict[str, float] = {"field": 2.0}
```
*The following should only be used for own Types*
```python
x= {"field": MyType()} # type: Dict[str, MyTpe]
```
### Tuples
For tuples, we specify the types of all the elements.
```python
x: Tuple[int, str, float] = (3, "yes", 7.5)
```
*The following should only be used for own Types*
```python
x = (3, "yes", MyType()) # type: : Tuple[int, str, MyType]
```

### Potential None / Null / Nill
Use Optional[] for values that could be None
```python
x: Optional[str] = some_function()
if x is not None:
    print(x)
```

## How type hint methods
This is how you annotate a function definition.
The template is: \
def method(param1: type) -> return_type:

### Standard hinting
```python
def stringify(num: int) -> str:
    return str(num)
    
# type "None" just like any other method that doesn't return anything
def __init__(self) -> None:
    pass

# And here's how you specify multiple arguments
def plus(num1: int, num2: int) -> int:
    return num1 + num2

# Add default value for an argument after the type annotation
def f(num1: int, my_float: float = 3.5) -> float:
    return num1 + my_float

# This is how you annotate a callable (function) value
x: function[[int, float], float] = f

# A generator function that yields ints is secretly just a function that
# returns an iterable (see below) of ints, so that"s how we annotate it
def f(n: int) -> Iterable[int]:
    i = 0
    while i < n:
        yield i
        i += 1

# An argument can be declared positional-only by giving it a name starting with two underscores:
def quux(__x: int) -> None:
    pass
```
## Class hinting
For instance methods, omit type for "self"
```python
def my_method(self, num: int, str1: str) -> str:
    return num * str1
```

You can use the ClassVar annotation to declare a class variable
```python
class MyClass:
    a_class_attribute: ClassVar[int] = 4
    a_class_attribute_list: ClassVar[List[str]]
```

# How to document in Python
These methods should be used in this Project.

## Document classes
To give a description of a class or a class-method use """ description """.
This makes the description available within python itself.

The class-documentation should cover:
1. Attributes
```python
class AClass:
    """
    Attributes
    ----------
        string : str
            what this attribute represents
    """
```
2. Methods
```Python
class AClass:
    """  
    Methods
    -------
        method(param=None)
            what this method dose
    """
```
## Document methods
1. Parameters
```python
def __init__(self, string: str, number: int = 2):
    """
    Parameters
    ----------
        string: str
            a string parameter 
        number: int, optional
            a number (default is 4)
    """
    pass
```
2. Returns
```python
def plus(operand_1: int, operand_2: int)-> int:
    """
    Returns
    -------   
        int
            Description of return value
    """
    return operand_1 + operand_2
```
3. Errors and Exceptions
```python
def method():
    """
    Raises
    ------
        BaseException
            raised in this method
    """
    raise BaseException("This is a Exception") 
```

## Document the module

Give the general idea of the module. \
And explain the imports.\
This is the first thing in a module file.

```python
"""
Just testing stuff

Import
------
    os
        to get access to the system time
"""
``` 

# Naming conventions
How stuff should be named.

## General
Use telling names for variables/attributes, methods and classes.

## Naming
Variables/attributes stay lowercase and words within should be separated with underline.
```python
a_attribute_name: str
```

Methods/functions stay lowercase and words within should be separated with underline.
```python
def method_name():
    pass
```

Classes in CamelCase
```python
class MyClass:
    pass
```

