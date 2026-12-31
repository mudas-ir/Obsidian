- A function is a block of code which only runs when it is called.
- A function can return data as a result.
- A function helps avoiding code repetition.

## Creating a Function
A function is defined using the `def` keyword, followed by a function name and parentheses:
```
def my_function():  
  print("Hello from a function")
```
This creates a function named `my_function` that prints "Hello from a function" when called.

## Calling a Function
To call a function, write its name followed by parentheses:
```
def my_function():  
  print("Hello from a function")  
  
my_function()
```

## Return Value
Functions can send data back to the code that called them using the `return` statement.

When a function reaches a `return` statement, it stops executing and sends the result back:
```
def get_greeting():  
  return "Hello from a function"  
  
message = get_greeting()  
print(message)
```

You can use the returned value directly:
```
def get_greeting():  
  return "Hello from a function"  
  
print(get_greeting())
```

**Note**: *If a function doesn't have a `return` statement, it returns `None` by default.*

## The pass Statement
Function definitions cannot be empty. If you need to create a function placeholder without any code, use the `pass` statement:
```
def my_function():  
  pass
```
The `pass` statement is often used when developing, allowing you to define the structure first and implement details later.

