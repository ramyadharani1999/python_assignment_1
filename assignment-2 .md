# Python Assignment 2: Data Structures & Conditional Statements

This repository/notebook contains solutions for **Python Assignment 2**, covering core Python data structures (**Lists**, **Dictionaries**, and **Sets**) as well as **Operators and Conditional Statements** (`if`, `elif`, `else`).

---

## 📋 Assignment Overview

1. **Lists**: Creation, modification (`append`, `insert`, `remove`, `pop`, `extend`, `sort`), aggregation (`min`, `max`, `sum`), and indexing/slicing.
2. **Dictionaries**: Creating key-value mappings, accessing elements, adding/updating entries, and inspecting `.keys()`, `.values()`, and `.items()`.
3. **Sets**: Deduplication behavior, immutability of indexing/item assignment, and set operations (`union` and `intersection`).
4. **Conditional Statements**: A Performance Category evaluator using `if`, `elif`, and `else` with boundary validation.

---

## 💻 Complete & Corrected Code Reference

### 1. List Operations
```python
# 1. List Creation
age_list = [24, 25, 26, 27, 28]
name_list = ["ramya", "balaji", "arun", "shalini", "kumar"]

# 2. List Modifications
name_list.append("Yazhini")
age_list.insert(2, 30)
name_list.remove("Yazhini")
age_list.pop()
age_list.extend([29, 30, 26])
age_list.sort(reverse=True)

print("Max age:", max(age_list))
print("Min age:", min(age_list))
print("Sum of ages:", sum(age_list))

# 3. Accessing List Elements
print("First element:", name_list[0])
print("Last element:", name_list[-1])
print("Index 2 to 4:", name_list[2:5])
name_list.reverse()
print("Reversed list:", name_list)
```

---

### 2. Dictionary Operations
```python
# a. Create dictionary
student_marks = {
    "ramya": 85,
    "balaji": 90,
    "arun": 75,
    "shalini": 80,
    "kumar": 95
}

# b. Access specific student's mark
print("Ramya's mark:", student_marks["ramya"])

# c. Add a new student
student_marks["Janani"] = 80

# d. Update an existing student's mark to 82
student_marks["ramya"] = 82

# e. Print keys, values, and items
print("Keys:", student_marks.keys())
print("Values:", student_marks.values())
print("Items:", student_marks.items())
```

---

### 3. Set Operations & Explanations
```python
# a. Create a set from a list with duplicate values
my_set = set(['a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'])
print(my_set)

# b. Attempt item assignment (raises TypeError)
# my_set[4] = 's'

# c & d. Union and Intersection
set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}

print("Union:", set1.union(set2))
print("Intersection:", set1.intersection(set2))
```

#### 📝 Analysis & Explanations
* **Output Analysis (`my_set`):** Even though `'a'` appears three times and `'i'` appears twice in the input list, the resulting set only contains the 5 unique vowels (`{'a', 'e', 'i', 'o', 'u'}`). This happens because **Python sets automatically remove duplicate elements** and store items in an **unordered** manner.
* **Error Explanation (`my_set[4] = 's'`):** Running this line raises `TypeError: 'set' object does not support item assignment`. Because **sets are unordered and unindexed**, elements do not have fixed positions, so you cannot access or modify them using an index like `my_set[4]`.

---

### 4. Performance Category Program
```python
score = int(input("Enter your score (0 to 10): "))

if score < 0 or score > 10:
    print("Invalid input! Please enter a score between 0 and 10.")
elif score > 7:
    print("Above Average: Excellent work! Keep up the great momentum.")
elif score >= 4:
    print("Average: Good effort! Keep practicing, there's room for improvement.")
else:
    print("Below Average: Need to improve your performance; consistent practice will lead to better results.")
```
link:https://colab.research.google.com/drive/1nVoydh7rFg6fCVu9BqqshZRmZhRQPjiY#scrollTo=slUdOOO6Fcom
