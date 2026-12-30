### print without a new line.
By default, the `print()` function ends with a new line.
If you want to print multiple words on the same line, you can use the `end` parameter:
```
print("Hello World!", end=" ")  
print("I will print on the same line.")
```
Note that we add a space after `end=" "` for better readability.

### The difference is **how Python treats the values.**
```
age = 25
print('Im 25 years old')
print('Im', age, 'years old')
print(f"Im {age} years old")
```

### Creating Variables
```
x = 4       # x is of type int  
x = "Khan"  # x is now of type str  
print(x)
```
#### Casting
```
x = str(3)    # x will be '3'  
y = int(3)    # y will be 3  
z = float(3)  # z will be 3.0
```

#### Get the type
You can get the data type of a variable with the `type()` function.
```
x = 5  
y = "Mudassir"  
print(type(x))  
print(type(y))
```

### Multi Words Variable Names
Variable names with more than one word can be difficult to read.
There are several techniques you can use to make them more readable:
#### Camel Case
Each word, except the first, starts with a capital letter:
```
myVariableName = "Mudassir"
```
#### Pascal Case
Each word starts with a capital letter:
```
MyVariableName = "Mudassir"
```
#### Snake Case
Each word is separated by an underscore character:
```
my_variable_name = "Mudassir"
```

### Output Variables
In the `print()`function, you output multiple variables, separated by a comma:
```
x = "Python"  
y = "is"  
z = "awesome"  
print(x, y, z)
```
You can also use the `+` operator to output multiple variables:
```
x = "Python "  
y = "is "  
z = "awesome"  
print(x + y + z)
```
Note: Notice the space character after `"Python "` and `"is "`, without them the result would be "Pythonisawesome".

For numbers, the `+` character works as a mathematical operator:
```
x = 5  
y = 10  
print(x + y)
```
In the `print()` function, when you try to combine a string and a number with the `+` operator, Python will give you an error:
```
x = 5  
y = "John"  
print(x + y)
```
The above Code will give you ERROR

The best way to output multiple variables in the `print()` function is to separate them with commas, which even support different data types:
```
x = 5  
y = "John"  
print(x, y)
```

### Python Data Types 
#### Built-in Data Types
Variables can store data of different types, and different types can do different things.
Python has the following data types built-in by default, in these categories:

| **Text Type:**      | **str**                      |
| ------------------- | ---------------------------- |
| **Numeric Types:**  | int, float, complex          |
| **Sequence Types:** | list, tuple, range           |
| **Mapping Type:**   | dict                         |
| **Set Types:**      | set, frozenset               |
| **Boolean Type:**   | bool                         |
| **Binary Types:**   | bytes, bytearray, memoryview |
| **None Type:**      | NoneType                     |
#### Setting the Data Type
In Python, the data type is set when you assign a value to a variable:

| **Example**                                      | **Data Type** |
| ------------------------------------------------ | ------------- |
| **x = "Hello World"**                            | str           |
| **x = 20**                                       | int           |
| **x = 20.5**                                     | float         |
| **x = 1j**                                       | complex       |
| **x = ["apple", "banana", "cherry"]**            | list          |
| **x = ("apple", "banana", "cherry")**            | tuple         |
| **x = range(6)**                                 | range         |
| **x = {"name" : "John", "age" : 36}**            | dict          |
| **x = {"apple", "banana", "cherry"}**            | set           |
| **x = frozenset({"apple", "banana", "cherry"})** | frozenset     |
| **x = True**                                     | bool          |
| **x = b"Hello"**                                 | bytes         |
| **x = bytearray(5)**                             | bytearray     |
| **x = memoryview(bytes(5))**                     | memoryview    |
| **x = None**                                     | NoneType      |

#### Setting the Specific Data Type
If you want to specify the data type, you can use the following constructor functions:

| **Example**                                      | **Data Type** |
| ------------------------------------------------ | ------------- |
| **x = str("Hello World")**                       | str           |
| **x = int(20)**                                  | int           |
| **x = float(20.5)**                              | float         |
| **x = complex(1j)**                              | complex       |
| **x = list(("apple", "banana", "cherry"))**      | list          |
| **x = tuple(("apple", "banana", "cherry"))**     | tuple         |
| **x = range(6)**                                 | range         |
| **x = dict(name="John", age=36)**                | dict          |
| **x = set(("apple", "banana", "cherry"))**       | set           |
| **x = frozenset(("apple", "banana", "cherry"))** | frozenset     |
| **x = bool(5)**                                  | bool          |
| **x = bytes(5)**                                 | bytes         |
| **x = bytearray(5)**                             | bytearray     |
| **x = memoryview(bytes(5))**                     | memoryview    |
### Type Conversion

You can convert from one type to another with the `int()`, `float()`, and `complex()` methods:
Example
Convert form one type to another:
```
x = 1    # int  
y = 2.8  # float  
z = 1j   # complex  
  
#convert from int to float:  
a = float(x)  
  
#convert from float to int:  
b = int(y)  
  
#convert from int to complex:  
c = complex(x)  
  
print(a)  
print(b)  
print(c)  
  
print(type(a))  
print(type(b))  
print(type(c))
```

**Note:** *You cannot convert complex numbers into another number type.*

### Random Number
Python does not have a `random()` function to make a random number, but Python has a built-in module called `random` that can be used to make random numbers:
Example:
Import the random module, and display a random number from 1 to 9:
```
import random
  
print(random.randrange(1, 10))
```


