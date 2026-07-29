# Python Basics Learning Course

A comprehensive guide to learning Python from zero experience. Follow this course in order for the best learning experience.

---

## Module 1: Getting Started with Python

### 1.1 What is Python?
Python is a high-level, interpreted programming language known for its simple and readable syntax. It's used everywhere:
- Web development (Django, Flask)
- Data science and machine learning (NumPy, Pandas, TensorFlow)
- Automation and scripting
- Game development
- Scientific computing

### 1.2 Why Learn Python?
- **Easy to read** - Code looks like natural language
- **Beginner-friendly** - Simple syntax without complex symbols
- **Powerful** - Can do complex tasks with simple code
- **In-demand** - Companies worldwide hire Python developers
- **Versatile** - Works for many different applications

### 1.3 Installation

**Windows:**
1. Go to [python.org](https://www.python.org)
2. Click "Downloads" → Download Python 3.x
3. Run the installer
4. ✅ Check "Add Python to PATH"
5. Click "Install Now"

**Mac:**
```bash
# Using Homebrew
brew install python3
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install python3
```

**Verify Installation:**
```bash
python --version
# or
python3 --version
```

### 1.4 Your First Program

Create a file called `hello.py`:
```python
print("Hello, World!")
```

Run it:
```bash
python hello.py
```

Output:
```
Hello, World!
```

**Congratulations! You've written your first Python program!**

---

## Module 2: Variables and Data Types

### 2.1 What are Variables?
A variable is a container that stores a value. Think of it like a box with a label.

```python
name = "Alice"
age = 25
height = 5.7
```

### 2.2 Naming Rules
- Use descriptive names: `student_name` (good) vs `sn` (bad)
- Start with a letter or underscore
- Use lowercase with underscores for multiple words (snake_case)
- Avoid Python reserved words (if, for, while, etc.)

```python
# ✅ Good variable names
student_age = 20
is_student = True
first_name = "John"

# ❌ Bad variable names
age = 20  # Too generic
x = "John"  # Not descriptive
2name = "John"  # Starts with number (ERROR)
```

### 2.3 Data Types

#### Strings (Text)
```python
name = "Alice"
message = 'Hello World'
long_text = """This is a
multi-line string"""

print(name)  # Output: Alice
```

#### Numbers

**Integers (whole numbers):**
```python
age = 25
count = -10
year = 2024
```

**Floats (decimal numbers):**
```python
height = 5.7
price = 19.99
temperature = -3.5
```

#### Booleans (True/False)
```python
is_student = True
is_adult = False
has_license = True
```

### 2.4 Type Checking
```python
x = 42
print(type(x))  # Output: <class 'int'>

y = "hello"
print(type(y))  # Output: <class 'str'>

z = 3.14
print(type(z))  # Output: <class 'float'>

is_valid = True
print(type(is_valid))  # Output: <class 'bool'>
```

---

## Module 3: Input and Output

### 3.1 Printing Output
```python
# Simple print
print("Hello!")

# Print multiple values
print("Name:", "Alice", "Age:", 25)

# Print with new lines
print("Line 1")
print("Line 2")

# Output:
# Line 1
# Line 2
```

### 3.2 Getting User Input
```python
# Get input from user
name = input("What is your name? ")
print("Hello, " + name)

# Input is always a string!
age_str = input("How old are you? ")
print(age_str)  # "25" (text, not number)
```

### 3.3 Type Conversion
```python
# Convert string to integer
age_str = input("How old are you? ")
age = int(age_str)  # Convert to number
print(age + 5)  # Now we can do math

# Convert to float
price_str = "19.99"
price = float(price_str)

# Convert to string
number = 42
text = str(number)  # "42"
```

### 3.4 String Formatting
```python
name = "Bob"
age = 30

# Method 1: Concatenation
print("My name is " + name + " and I am " + str(age))

# Method 2: f-strings (modern, recommended)
print(f"My name is {name} and I am {age}")

# Method 3: .format()
print("My name is {} and I am {}".format(name, age))
```

---

## Module 4: Basic Operations

### 4.1 Arithmetic Operations
```python
# Addition
print(5 + 3)  # Output: 8

# Subtraction
print(10 - 4)  # Output: 6

# Multiplication
print(6 * 7)  # Output: 42

# Division (returns float)
print(20 / 4)  # Output: 5.0

# Floor Division (rounds down)
print(20 // 3)  # Output: 6

# Modulo (remainder)
print(20 % 3)  # Output: 2

# Exponent (power)
print(2 ** 3)  # Output: 8
```

### 4.2 String Operations
```python
# Concatenation (joining strings)
greeting = "Hello" + " " + "World"
print(greeting)  # Output: Hello World

# String repetition
print("Ha" * 3)  # Output: HaHaHa

# String length
text = "Python"
print(len(text))  # Output: 6
```

### 4.3 Assignment Operators
```python
x = 10
x = x + 5  # x is now 15

# Shorthand
x += 5  # Same as x = x + 5
x -= 3  # Same as x = x - 3
x *= 2  # Same as x = x * 2
x /= 4  # Same as x = x / 4
```

---

## Module 5: Conditional Statements (If/Else)

### 5.1 Comparison Operators
```python
# Equal to
5 == 5  # True
5 == 6  # False

# Not equal to
5 != 6  # True

# Greater than
10 > 5  # True

# Less than
3 < 8  # True

# Greater than or equal to
10 >= 10  # True

# Less than or equal to
5 <= 5  # True
```

### 5.2 If Statements
```python
age = 18

if age >= 18:
    print("You are an adult")

# Output: You are an adult
```

### 5.3 If-Else Statements
```python
age = 15

if age >= 18:
    print("You can vote")
else:
    print("You cannot vote yet")

# Output: You cannot vote yet
```

### 5.4 If-Elif-Else Statements
```python
score = 75

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")

# Output: Grade: C
```

### 5.5 Logical Operators
```python
# AND - both conditions must be True
age = 20
has_license = True
if age >= 18 and has_license:
    print("You can drive")

# OR - at least one condition must be True
day = "Saturday"
if day == "Saturday" or day == "Sunday":
    print("It's the weekend")

# NOT - reverses the condition
is_raining = False
if not is_raining:
    print("No rain today")
```

---

## Module 6: Loops

### 6.1 While Loop
Repeats code while a condition is True:

```python
count = 1
while count <= 5:
    print(f"Count: {count}")
    count = count + 1

# Output:
# Count: 1
# Count: 2
# Count: 3
# Count: 4
# Count: 5
```

### 6.2 For Loop
Repeats code for each item in a sequence:

```python
# Loop through numbers
for i in range(1, 6):
    print(f"Number: {i}")

# Output:
# Number: 1
# Number: 2
# Number: 3
# Number: 4
# Number: 5
```

**range() function:**
```python
range(5)       # 0, 1, 2, 3, 4
range(1, 6)    # 1, 2, 3, 4, 5
range(1, 10, 2)  # 1, 3, 5, 7, 9 (step by 2)
```

### 6.3 Looping Through Strings and Lists
```python
name = "Python"
for letter in name:
    print(letter)

# Output:
# P
# y
# t
# h
# o
# n
```

### 6.4 Break and Continue
```python
# break - exit the loop
for i in range(1, 11):
    if i == 5:
        break
    print(i)
# Output: 1 2 3 4

# continue - skip to next iteration
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
# Output: 1 2 4 5
```

---

## Module 7: Lists and Collections

### 7.1 Lists
An ordered collection of items:

```python
# Create a list
fruits = ["apple", "banana", "orange"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]

# Print the list
print(fruits)  # Output: ['apple', 'banana', 'orange']
```

### 7.2 Accessing List Items
```python
fruits = ["apple", "banana", "orange"]

# Indexing (starts at 0)
print(fruits[0])   # Output: apple
print(fruits[1])   # Output: banana
print(fruits[-1])  # Output: orange (last item)

# Slicing
print(fruits[0:2])   # Output: ['apple', 'banana']
print(fruits[1:])    # Output: ['banana', 'orange']
print(fruits[:2])    # Output: ['apple', 'banana']
```

### 7.3 List Methods
```python
fruits = ["apple", "banana"]

# Add items
fruits.append("orange")  # Add at end
fruits.insert(0, "grape")  # Add at position

# Remove items
fruits.remove("banana")  # Remove specific item
item = fruits.pop()  # Remove and return last item

# Other methods
print(len(fruits))  # Length
print("apple" in fruits)  # Check if item exists
fruits.sort()  # Sort list
fruits.reverse()  # Reverse order
```

### 7.4 Looping Through Lists
```python
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)

# With index
for i in range(len(fruits)):
    print(f"{i}: {fruits[i]}")
```

### 7.5 Tuples (Immutable Lists)
```python
# Tuples cannot be changed
coordinates = (10, 20)
print(coordinates[0])  # Output: 10

# Trying to modify causes error
# coordinates[0] = 15  # ERROR!
```

### 7.6 Dictionaries (Key-Value Pairs)
```python
# Create a dictionary
student = {
    "name": "Alice",
    "age": 20,
    "grade": "A"
}

# Access values
print(student["name"])  # Output: Alice

# Add/modify values
student["age"] = 21
student["email"] = "alice@email.com"

# Remove values
del student["grade"]

# Loop through dictionary
for key, value in student.items():
    print(f"{key}: {value}")
```

---

## Module 8: Functions

### 8.1 What are Functions?
Reusable blocks of code that perform a specific task.

```python
# Define a function
def greet():
    print("Hello!")

# Call the function
greet()  # Output: Hello!
greet()  # Output: Hello!
```

### 8.2 Functions with Parameters
```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")   # Output: Hello, Alice!
greet("Bob")     # Output: Hello, Bob!
```

### 8.3 Functions with Return Values
```python
def add(a, b):
    result = a + b
    return result

sum = add(5, 3)
print(sum)  # Output: 8

# Can also return multiple values
def get_name_age():
    return "Alice", 25

name, age = get_name_age()
print(name)  # Output: Alice
print(age)   # Output: 25
```

### 8.4 Default Parameters
```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")              # Output: Hello, Alice!
greet("Bob", "Hi")          # Output: Hi, Bob!
greet("Charlie", "Hey")     # Output: Hey, Charlie!
```

### 8.5 Function Documentation
```python
def calculate_area(length, width):
    """
    Calculate the area of a rectangle.
    
    Args:
        length: The length of the rectangle
        width: The width of the rectangle
    
    Returns:
        The area of the rectangle
    """
    return length * width

area = calculate_area(5, 3)
print(area)  # Output: 15
```

---

## Module 9: Working with Strings

### 9.1 String Methods
```python
text = "Hello World"

# Convert case
print(text.upper())           # HELLO WORLD
print(text.lower())           # hello world
print(text.capitalize())      # Hello world
print(text.title())           # Hello World

# Check content
print(text.startswith("Hello"))  # True
print(text.endswith("World"))    # True
print("World" in text)           # True

# Find and replace
print(text.find("World"))     # 6 (position)
print(text.replace("World", "Python"))  # Hello Python

# Split and join
words = text.split()          # ['Hello', 'World']
joined = "-".join(words)      # Hello-World

# Remove whitespace
text_with_spaces = "  hello  "
print(text_with_spaces.strip())  # hello
```

### 9.2 String Slicing
```python
text = "Python"

print(text[0])      # P (first character)
print(text[0:3])    # Pyt (characters 0-2)
print(text[3:])     # hon (from position 3 to end)
print(text[:3])     # Pyt (from start to position 2)
print(text[-1])     # n (last character)
print(text[::-1])   # nohtyP (reversed)
```

---

## Module 10: File Handling

### 10.1 Reading Files
```python
# Open and read file
file = open("data.txt", "r")  # "r" = read mode
content = file.read()
print(content)
file.close()

# Better way (automatically closes file)
with open("data.txt", "r") as file:
    content = file.read()
    print(content)

# Read line by line
with open("data.txt", "r") as file:
    for line in file:
        print(line.strip())
```

### 10.2 Writing Files
```python
# Write to file (overwrites existing content)
with open("output.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("This is a new file.")

# Append to file (adds to end)
with open("output.txt", "a") as file:
    file.write("\nAdding more content")
```

### 10.3 File Modes
```python
"r"   # Read (default)
"w"   # Write (overwrites)
"a"   # Append (adds to end)
"x"   # Create (fails if file exists)
"r+"  # Read and write
```

---

## Module 11: Error Handling

### 11.1 Try-Except
```python
# Handle errors gracefully
try:
    age = int(input("Enter your age: "))
    print(f"You are {age} years old")
except ValueError:
    print("Please enter a valid number!")
```

### 11.2 Multiple Exceptions
```python
try:
    file = open("data.txt", "r")
    age = int(file.read())
except FileNotFoundError:
    print("File not found!")
except ValueError:
    print("Invalid number!")
```

### 11.3 Finally Block
```python
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found!")
finally:
    print("This always runs")
    file.close()
```

---

## Module 12: Object-Oriented Programming (Basics)

### 12.1 Classes and Objects
```python
# Define a class
class Car:
    def __init__(self, color, model):
        self.color = color
        self.model = model
    
    def drive(self):
        print(f"The {self.color} {self.model} is driving")

# Create objects (instances)
car1 = Car("red", "Tesla")
car2 = Car("blue", "BMW")

# Call methods
car1.drive()  # Output: The red Tesla is driving
car2.drive()  # Output: The blue BMW is driving
```

### 12.2 Attributes and Methods
```python
class Student:
    def __init__(self, name, age):
        self.name = name  # Attribute
        self.age = age
    
    def study(self):  # Method
        print(f"{self.name} is studying")
    
    def get_age(self):  # Method
        return self.age

student = Student("Alice", 20)
print(student.name)    # Alice
print(student.get_age())  # 20
student.study()        # Alice is studying
```

---

## Module 13: Common Built-in Functions

```python
# abs() - absolute value
print(abs(-5))  # 5

# max() - maximum value
print(max(1, 5, 3))  # 5

# min() - minimum value
print(min(1, 5, 3))  # 1

# sum() - sum of values
print(sum([1, 2, 3, 4, 5]))  # 15

# len() - length
print(len("Python"))  # 6

# round() - round number
print(round(3.7))  # 4

# sorted() - sort items
print(sorted([3, 1, 4, 1, 5]))  # [1, 1, 3, 4, 5]

# enumerate() - get index and value
for i, fruit in enumerate(["apple", "banana", "orange"]):
    print(f"{i}: {fruit}")

# zip() - combine lists
names = ["Alice", "Bob"]
ages = [20, 25]
for name, age in zip(names, ages):
    print(f"{name} is {age}")
```

---

## Module 14: List Comprehensions

A concise way to create lists:

```python
# Traditional way
numbers = []
for i in range(1, 6):
    numbers.append(i * 2)
print(numbers)  # [2, 4, 6, 8, 10]

# List comprehension
numbers = [i * 2 for i in range(1, 6)]
print(numbers)  # [2, 4, 6, 8, 10]

# With condition
even_numbers = [i for i in range(1, 11) if i % 2 == 0]
print(even_numbers)  # [2, 4, 6, 8, 10]
```

---

## Practice Projects

### Project 1: Simple Calculator
```python
def calculator():
    num1 = float(input("Enter first number: "))
    operator = input("Enter operator (+, -, *, /): ")
    num2 = float(input("Enter second number: "))
    
    if operator == "+":
        print(num1 + num2)
    elif operator == "-":
        print(num1 - num2)
    elif operator == "*":
        print(num1 * num2)
    elif operator == "/":
        if num2 != 0:
            print(num1 / num2)
        else:
            print("Cannot divide by zero!")
    else:
        print("Invalid operator!")

calculator()
```

### Project 2: Guess the Number Game
```python
import random

secret = random.randint(1, 100)
guesses = 0

while True:
    guess = int(input("Guess the number (1-100): "))
    guesses += 1
    
    if guess < secret:
        print("Too low!")
    elif guess > secret:
        print("Too high!")
    else:
        print(f"Correct! It took {guesses} guesses.")
        break
```

### Project 3: To-Do List
```python
tasks = []

while True:
    print("\n1. Add task  2. View tasks  3. Delete task  4. Quit")
    choice = input("Choose: ")
    
    if choice == "1":
        task = input("Enter task: ")
        tasks.append(task)
        print("Task added!")
    elif choice == "2":
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")
    elif choice == "3":
        num = int(input("Delete task number: "))
        if 0 < num <= len(tasks):
            tasks.pop(num - 1)
            print("Task deleted!")
    elif choice == "4":
        print("Goodbye!")
        break
```

---

## Tips for Success

1. **Practice constantly** - Write code every day
2. **Read error messages** - They tell you what's wrong
3. **Use the Python documentation** - Official docs are your friend
4. **Start small** - Master basics before moving to advanced topics
5. **Debug your code** - Use print() to see what's happening
6. **Join communities** - Learn from others on Stack Overflow, Reddit
7. **Build projects** - Apply what you learn to real projects
8. **Read others' code** - See how experienced programmers solve problems

---

## Next Steps

After completing this course:
- Learn about **modules and packages** (import statements)
- Explore **popular libraries** (NumPy, Pandas, Flask)
- Build **real-world projects**
- Consider **web development** with Django or Flask
- Explore **data science** with Python

---

## Useful Resources

- [Python Official Documentation](https://docs.python.org/3/)
- [Real Python Tutorials](https://realpython.com)
- [W3Schools Python Tutorial](https://www.w3schools.com/python/)
- [Codecademy Python Course](https://www.codecademy.com)
- [Python Stack Overflow](https://stackoverflow.com/questions/tagged/python)

---

**Happy Learning! 🐍**
