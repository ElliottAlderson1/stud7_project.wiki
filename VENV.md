## Virtual Environments
- ```python3 -m pip install --upgrade pip --user``` - install and upgrade pip
   - ```-m``` - specifies module
- ```python3 -m venv <name>``` - creates a new virtual environment
- ```source <path to bin/activate>``` - Activates a virtual environment
- After creating a new virtual environment it is important to update pip.
   - ```pip install --upgrade pip``` - upgrade pip
- ```pip list``` - list installed packages
- ```pip install <module>``` - install listed module/s
- ```pip show <module>``` - show information about the module
- ```pip uninstall <module> -y``` - uninstall module
   - ```-r``` - used to specify a requirements file.
- ```pip freeze > <file>``` saves installed modules to specified file
- ```deactivate``` - deactivates the virtual environment
- There are global and local environments. When you are calling ```pip3/python3``` you are referring to the global environment. When you call ```pip/python``` you are referring to the local environment.


## Operators
- Arithmetic Operators
   - + - add
   - - - subtract
   - * - multiply
   - / - divide
   - % - modulo
   - // - integer division
   - ** - exponent
- Comparison Operators
   - == - __eq__ - equal to
   - != - __ne__ - not equal to
   - \> - __gt__ - greater than
   - < - __lt__ - less than
   - \>= - __ge__ - greater than or equal to
   - <= - __le__ - less than or equal to
   - Able to overload comparison operators by defining the respective function in a class.
- Logical Operators
   - and - only true if both are true
   - not - opposite of input
   - or - true if both are not false
   - There is a priority NOT > AND > OR
- Bitwise Operators
   - & - AND
   - | - OR
   - ^ - XOR
   - ~ - NOT
   - \>> - BINARY RIGHT SHIFT
   - << - BINARY LEFT SHIFT
- Order of Operations
   - ```(), **, ~, *, /, //, %, +, -, <<, >>, &, ^, |, ==, !=, >, >=, <, <=, is, is not, in, not in, not, and, or```


## Strings
- ```+``` - concatenates strings
- string interpolation
  - operator - ```sayHi = "hello, %s!" %s
     - %s - string
     - %c - character
     - %i/d - integer
     - %f - float
     - %e - exponent
     - %x - hexadecimal
     - %o - octal
  - .format - ```str1 = "{} uses {}.".format("New York", "EST")
  - f-strings - ```str = f'1 {unit}'
  - template - t1 = Template("Destination: $place.")
  - Slicing - returns string at the provided indexes
>>```python
>>s = 'foobar'
>>s[2:5]
>>'oba'
>>```
- Methods:
  - ```capitalize()``` - Capitalize beginning of sentences.
  - ```casefold()``` - More aggressive lower method.
  - ```count(ch)``` - return the number of chars in the string.
  - ```find(pattern)``` - returns lowest index found at the beginning of the pattern.
  - ```index(pattern)``` - Like find but raises an error if not found.
  - ```isalnum()``` - returns true if all characters in string are alphanumeric
  - ```isalpha()``` - returns true if all characters are alphabetic.
  - ```isascii()``` - returns true if all characters are ASCII
  - ```isdecimal()``` - returns true if all characters are decimal characters.
  - ```isdigit()``` - returns true if all characters are digits
  - ```islower()``` - returns true if all characters are lowercase
  - ```isupper()``` - returns true if all characters are uppercase
  - ```upper()``` - returns string in uppercase
  - ```lower()``` - returns string in lowercase
  - ```replace(pattern, pattern)``` - replaces the first pattern with the second.
  - ```lstrip(<chars>)``` - removes leading characters from the string
  - ```partition(pattern)``` - breaks apart the string at the first occurrence of pattern returns as a 3 part tuple. The portion before will be in the first part, the pattern in the middle, and the rest afterwards.
  - ```title()``` - return string with every first letter of all words capitalized.
  - ```swapcase()``` - upper to lower, lower to upper.
  - ```split(delimiter)``` - returns list with string broken up based on delimiter
  - ```"".join(<list/strings>)``` - used to join elements with the supplied string.


