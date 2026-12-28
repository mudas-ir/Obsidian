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
