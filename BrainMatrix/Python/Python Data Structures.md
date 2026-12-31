# Lists

## What is a List?
A List allows us to store multiple values in a single variable.

Example:
Without a list:
```
temperature1 = 28.5
temperature2 = 29.2
temperature3 = 30.1
temperature4 = 31.5
temperature5 = 32.0
```

Using a list:
```
temperatures = [28.5, 29.2, 30.1, 31.5, 32.0]
```

## How to Create a List
Python lists use square brackets `[]`.
```
temperatures = [28.5, 29.2, 30.1, 31.5, 32.0]

print(temperatures)
```

Output:
```
[28.5, 29.2, 30.1, 31.5, 32.0]
```

A list can contain different data types:
```
data = [25, 30.5, "Sensor", True]
```

## List Modification

### Adding elements – `append()`
Syntax:
```
list_name.append(value)
```
`append()` always adds the new element at the end of the list.

### Adding elements – `insert()`
If you want to add an element at a particular position
Syntax:
```
list_name.add(index, value)
```

### Removing elements – `remove()`
If you want to remove a value from the list
Syntax:
```
list_name.remove(value)
```
`remove()` searches for the specified value and removes its first occurrence.

### Removing elements – `pop()`
`pop()` removes an element using its index.
Syntax:
```
list_name.pop(index)
```

# Tuples

## What is a Tuple?
A tuple is a data structure used to store multiple values in a single variable.
It is similar to a list, but there is one important difference:
**A tuple cannot be modified after it is created.**

Why?
Because tuples are **immutable**.
Immutable means their elements cannot be changed after creation.
## Creating a Tuple
```
temperatures = (25, 30, 35, 40)
```
Notice the difference:
- Lists use square brackets `[]`.
- Tuples use parentheses `()`.

# Dictionaries
What is a Dictionary?
	A dictionary stores information in **key-value pairs**.

Syntax:
my_dict = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3"
}

Example:
student = {
    "name": "Mudassir",
    "age": 25,
    "grade": "A+"
}

- We can access Dictionary values using there keys
- Dictionary items are ordered, changeable, and do not allow duplicates.
- Dictionaries are written with curly brackets, and have keys and values.
- When we say that dictionaries are ordered, it means that the items have a defined order, and that order will not change.
- Dictionaries are changeable, meaning that we can change, add or remove items after the dictionary has been created.
- Dictionaries cannot have two items with the same key, Duplicate values will overwrite existing values
- To determine how many items a dictionary has, use the `len()` function.
- The values in dictionary items can be of any data type.
- It is also possible to use the `dict()` constructor to make a dictionary.
```
thisdict = dict(name = "Mudassir", age = 25, country = "Norway")  
print(thisdict)
```

## Accessing Dictionary Values
```
sensor_data = {
    "LM35": 30.5,
    "DHT11": 32.0,
    "DS18B20": 28.5
}

print(sensor_data["LM35"])
print(sensor_data["DHT11"])
```

## Modifying Dictionary Values
```
sensor_data["LM35"] = 35.0

print(sensor_data)
```

## Adding a New Element
Simply assign a value to a new key.
```
sensor_data["BMP280"] = 29.5

print(sensor_data)
```

## Removing an Element
Use `pop()` with the key.
```
sensor_data.pop("DHT11")

print(sensor_data)
```

## Accessing all keys
Python provides the `keys()` method.
```
sensor_data = {
    "LM35": 25.5,
    "DHT11": 30.0,
    "BMP280": 32.5
}

print(sensor_data.keys())
```
Output:
```
dict_keys(['LM35', 'DHT11', 'BMP280'])
```

## Accessing all values
Use the `values()` method.
```
print(sensor_data.values())
```
Output:
```
dict_values([25.5, 30.0, 32.5])
```

## Accessing keys using a `for` loop
```
for sensor in sensor_data:
    print(sensor)
```
Output:
```
LM35
DHT11
BMP280
```
When you loop directly through a dictionary, Python gives you its keys.

## Accessing keys and values together
Use the `items()` method.
```
for sensor, temperature in sensor_data.items():
    print(sensor, ":", temperature)
```
Output:
```
LM35 : 25.5
DHT11 : 30.0
BMP280 : 32.5
```
Here:
- `sensor` receives the key.
- `temperature` receives the corresponding value.

# Functions

