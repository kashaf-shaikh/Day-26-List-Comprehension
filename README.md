# Day 26 – List Comprehension

## Project Overview

This project demonstrates the use of List Comprehension in Python to create new lists from existing lists, strings, and ranges.

List Comprehension provides a shorter and cleaner way to create lists without writing traditional `for` loops.

In this project, I practised transforming numbers, working with strings, extracting specific characters, filtering values using conditions, and creating new lists based on different requirements.

The project also covers Conditional List Comprehension, which allows us to include only those elements that satisfy a particular condition.

This project is part of my **100 Days of Python** learning journey.

## Topics Covered

- Basic List Comprehension
- Working with Lists
- Working with Strings
- List Comprehension with `range()`
- Character Extraction
- Conditional List Comprehension
- Filtering Vowels
- Extracting Digits from Strings
- String Methods: `lower()`, `upper()`, and `isnumeric()`

## 1. Basic List Comprehension

List Comprehension allows us to create a new list by performing an operation on every element of an existing sequence.

**Syntax:**

```python
new_list = [new_item for item in list]
```

**Example:**

```python
numbers = [1, 2, 3]

new_list = [num * 5 for num in numbers]

print(new_list)
```

**Output:**

```text
[5, 10, 15]
```

**Explanation:**

- `num` represents each element from the original list.
- `num * 5` performs multiplication on each element.
- The resulting values are automatically collected into a new list.

## 2. Transforming an Existing List

List Comprehension can also be used to transform the values of an existing list.

**Example:**

```python
number = [10, 20, 30, 40, 50]

new_list_1 = [n * 2 for n in number]

print(new_list_1)
```

**Output:**

```text
[20, 40, 60, 80, 100]
```

**Explanation:**

Each number from the original list is multiplied by 2, and the results are stored in a new list.

## 3. Working with Strings

A string can also be used as a sequence in List Comprehension.

Each character can be accessed individually and transformed.

**Example:**

```python
name = "Angela"

new_string_list = [letter.lower() for letter in name]

print(new_string_list)
```

**Output:**

```text
['a', 'n', 'g', 'e', 'l', 'a']
```

**Explanation:**

- Python iterates through every character in `"Angela"`.
- The `lower()` method converts each character into lowercase.
- Each converted character is stored as an individual list element.

## 4. List Comprehension with range()

List Comprehension can also work with the `range()` function.

**Example:**

```python
new_list_range = [number * 2 for number in range(1, 5)]

print(new_list_range)
```

**Output:**

```text
[2, 4, 6, 8]
```

**Explanation:**

- `range(1, 5)` generates numbers from 1 to 4.
- Each number is multiplied by 2.
- The resulting values are stored in a new list.

## 5. Extracting Characters from a String

List Comprehension can convert a string into a list containing individual characters.

**Example:**

```python
word = "python"

list_of_words = [letter for letter in word]

print(list_of_words)
```

**Output:**

```text
['p', 'y', 't', 'h', 'o', 'n']
```

**Explanation:**

The loop processes every character in the string and stores each character separately in a list.

## 6. Conditional List Comprehension

Conditional List Comprehension allows us to filter elements based on a condition.

Only elements that satisfy the condition are included in the new list.

**Syntax:**

```python
new_list = [new_item for item in list if condition]
```

**Example:**

```python
names = ["Alex", "Beth", "Caroline", "Dave", "Eleanor", "Freddie"]

short_name = [name.upper() for name in names if len(name) < 5]

print(short_name)
```

**Output:**

```text
['ALEX', 'BETH', 'DAVE']
```

**Explanation:**

- `for name in names` iterates through every name.
- `len(name) < 5` checks whether the name contains fewer than five characters.
- `name.upper()` converts qualifying names into uppercase.
- Only names satisfying the condition are added to the new list.

## 7. Extracting Vowels from a String

Conditional List Comprehension can extract specific characters from a string.

**Example:**

```python
sentence = "hello world"

vowel_list = [
    letter
    for letter in sentence
    if letter in ["a", "e", "i", "o", "u"]
]

print(vowel_list)
```

**Output:**

```text
['e', 'o', 'o']
```

**Explanation:**

- Python checks every character in the sentence.
- The `in` operator checks whether the character belongs to the vowel list.
- Only matching vowels are added to the resulting list.

## 8. Extracting Digits from a String

The `isnumeric()` string method checks whether a character represents a numeric value.

It can be used with Conditional List Comprehension to extract numeric characters from a string.

**Example:**

```python
text = "Python123Code456"

only_digit_list = [
    letter for letter in text if letter.isnumeric()
]

print(only_digit_list)
```

**Output:**

```text
['1', '2', '3', '4', '5', '6']
```

**Explanation:**

- Python iterates through each character in the string.
- `isnumeric()` checks whether the character is numeric.
- Only numeric characters are included in the new list.

## Python Concepts Used

| Concept | How It Is Used |
|---|---|
| List Comprehension | Creating new lists in a concise way |
| For Loop | Iterating through lists, strings, and ranges |
| Conditional Filtering | Including elements that satisfy a condition |
| Strings | Processing individual characters |
| `range()` | Generating a sequence of numbers |
| `len()` | Checking the length of names |
| `lower()` | Converting characters into lowercase |
| `upper()` | Converting names into uppercase |
| `isnumeric()` | Checking whether a character is numeric |
| `in` Operator | Checking whether a character exists in a collection |

## Project Structure

```text
Day-26-List-Comprehension/
│
├── main.py       # List Comprehension examples and exercises
└── README.md     # Project documentation
```

## How to Run the Project

### Prerequisites

- Python 3 installed on your system.
- VS Code, PyCharm, or another Python code editor.

### Steps

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Day-26-List-Comprehension
```

**3. Run the program**

```bash
python main.py
```

## What I Learned

Through this project, I practised:

- Creating lists using List Comprehension.
- Transforming existing list elements.
- Applying List Comprehension to strings and ranges.
- Extracting individual characters from strings.
- Filtering elements using conditions.
- Extracting vowels from a sentence.
- Extracting numeric characters from a string.
- Combining string methods with List Comprehension.
- Writing cleaner and more concise Python code.

## Learning Journey

**100 Days of Python – Day 26**

This project helped me understand how List Comprehension simplifies list creation, transformation, and filtering in Python.