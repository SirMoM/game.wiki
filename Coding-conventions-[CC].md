```diff



- If you want a pull request to be accepted then be sure to read this




```
***

# Type hints in Python


# How to document in Python
These methodes should be used in this Projekt.

## Document classes
To give a discription of a class or a class-methode use ''' description '''.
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
   methode(param=None)
        what this methode dose

'''
```
## Document methodes
1. Parameters
```Python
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

3. Returns
```Python
def plus(operant_1: int, operant_2: int)-> int:
'''
   Returns
   -------   
      int
         Description of return value
'''
   return operant_1 + operant_2
```
### Examples
```Python
class SimpleClass:
'''Class docstrings go here.
   
    Attributes
    ----------
    string : str
        a string to print out
    nummber: int
        a number (default 4)
    Methods
    -------
    say_hello()
        Prints the string and the nummber

'''
    def say_hello(self):
        """Class method docstrings go here."""
        print(string + nummber)

```

# Python classes
Every class should have a 