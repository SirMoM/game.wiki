```diff



- If you want a pull request to be accepted then be sure to read this




```
***

# Type hints in Python


# How to document in Python
These methods should be used in this Projekt.

## Document classes
To give a description of a class or a class-method use ''' description '''.
This makes the description available within python itself.

The class-documentation should cover:
1. Attributes
```python
class A_Class:
'''
   Attributes
   ----------
   string : str
        what this attribute represents
'''
```
2. Methods
```Python
class A_Class:
'''  
   Methods
   -------
   method(param=None)
        what this method dose

'''
```
## Document methodes
1. Parameters
```python
def __init__(self, string: str, int: int = 2):
'''
   Parameters
   ----------
      string: str
         a string parameter 
      int: int, optional
         a number (default is 4)
   pass
'''
```
2. Returns
```python
def plus(operand_1: int, operand_2: int)-> int:
'''
   Returns
   -------   
      int
         Description of return value
'''
    return operand_1 + operand_2
```
3. Errors and Exceptions
```python
def method():
'''
   Raises
   ------
      BaseException
         raised in this method
'''
    raise BaseException("This is a Exception") 
```

## Document the module
