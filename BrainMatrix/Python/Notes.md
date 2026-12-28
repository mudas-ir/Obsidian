# print without a new line.
By default, the `print()` function ends with a new line.
If you want to print multiple words on the same line, you can use the `end` parameter:
```
print("Hello World!", end=" ")  
print("I will print on the same line.")
```
Note that we add a space after `end=" "` for better readability.

# The difference is **how Python treats the values.**
```
age = 25
print('Im 25 years old')
print('Im', age, 'years old')
print(f"Im {age} years old")
```
