# Coding Standards:

## Introduction:
Python is a scripting language and it is quite simple.To ensure properly formatted code,the python language has some programming guidelines outlined in PEP8- for example consistent indentation,a specific line length etc.It was designed with an emphasis on code readability,and its syntax allows programmers to express their concepts in fewer lines of code.We are going to use python 3 version for our project




## Variable naming convention:
A variable can have a short name with lower case (like x and y) or a more descriptive name (age, carname, total_volume)  .In python variable we don’t have to define the type of variable.
### Example:
 if we write
x=3;
The python interpreter detect it as an integer,or if we declare
x=”Apple”
The type of variable x is considered as string
Rules for Python variables:
A variable name must start with a letter or the underscore character
A variable name cannot start with a number
A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
Variable names are case-sensitive (age, Age and AGE are three different variables)


## Method naming convention:
Method names should have lowercase letters with words separately by underscores.To avoid name clashes with subclasses,use two leading underscores to invoke Python’s naming convention.Non-public method should begin with a single underscore.For example:

class Pet(object):#This is class
   def my_method(self):#This is method
      print("I am a Cat")
cat = Pet()
cat.my_method()
Output: I am a Cat







## Constant naming convention:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.For  Examples include 

MAX_OVERFLOW 
 TOTAL.

Class naming convention:

Indentation:

Indentation refers to the spaces at the beginning of a code line. Python uses indentation to indicate a block of code. In this project, we will use 4 spaces per indentation level. 
### Example:
if number % 2 == 0: 
    print(“Even number”) 
 
## Imports:
Python modules can get access to code from another module by importing the file/function using the import keyword. 
Always put the imports at the top of the file before module globals and constants
Imports should be on separate lines
Group imports in the following orders:
Standard library imports.
Related library imports.
Local library specific imports.

## String Quotes:
In python, Single quote and double quote both are allowed for wrapping Strings. However we’ll use double quotes to contain Strings.
### Example:
                 string = “This is a string”


## Comments:






