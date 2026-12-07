---
outline: deep
title: Lab 3 - Lists
---

# Lab 03: Lists

## Get the Latest Changes

<Steps>

1. If your fork on **GitHub** says it is behind, click `Sync fork` → `Update branch`. See [Sync Your Fork](./pre-lab-01.md#syncing-your-fork).

2. Pull the changes to your computer:

   ```console
   $ git pull
   Already up to date.
   ```

   If there were new files, you see a list of them and `Fast-forward` instead.

</Steps>

## Why Do We Need Data Structures?

Launch **VS Code** and open the `exercise.py` file in `/labs/lab03/`. We'll discover why storing multiple values in individual variables becomes a nightmare.

### The Problem with Individual Variables

Imagine you're building a student grade system for your class. You need to store scores for just 5 students. Copy this code into your `exercise.py` file:

```python
# Storing 5 student scores
score1 = 85
score2 = 92
score3 = 78
score4 = 88
score5 = 95

# To find the average... we need to manually add each one
total = score1 + score2 + score3 + score4 + score5
average = total / 5
print(f"Average score: {average}")
```

Run this code. It works, but notice the problems:

1. You had to create 5 separate variables
2. You had to manually type each variable name in the calculation
3. The calculation formula changes if you add or remove students

Now imagine you have 50 students. Or 500 students. You'd need to create 500 variables and type all 500 names in your calculation.

::: warning PROBLEM
Individual variables don't scale. The more data you have, the more unmanageable your code becomes. You can't loop through variables, and every change requires editing multiple lines.
:::

### The Solution: Lists

Replace all the code in your `exercise.py` with this:

```python
# Store all scores in ONE list
scores = [85, 92, 78, 88, 95]

# Now we can access individual scores by index
print(f"First score: {scores[0]}")
print(f"Third score: {scores[2]}")
print(f"Last score: {scores[4]}")
```

Run this code. Look at the difference:

- **One variable** instead of five
- **Organized by position** - you can access any score using its index
- **Adding more students?** Just add numbers to the list

Try adding more scores to the list:
```python
scores = [85, 92, 78, 88, 95, 73, 91, 87]
print(f"We now have {scores} scores")
```

Run it again. The list grows easily.

::: tip DATA STRUCTURES
A **data structure** is a way to organize and store multiple values so they can be used efficiently. Instead of many variables, you use ONE structure that holds everything.
:::

## What is a List?

A list is **Python**'s most commonly used data structure. Think of it as a numbered container where you can store multiple items in a specific order.

### Creating Your First List

Copy this code into your `exercise.py`:

```python
# Creating different types of lists
fruits = ["apple", "banana", "cherry"]
numbers = [10, 20, 30, 40, 50]
prices = [19.99, 24.50, 15.00]

print(fruits)
print(numbers)
print(prices)
```

Run this code. What do you see?

Each list is printed with square brackets `[ ]` and commas separating the items. This is how **Python** represents lists.

### List Structure

Every list has these components:

```python
fruits = ["apple", "banana", "kiwi"]
```

| Component | Value |
|-----------|-------|
| **List name** | `fruits` |
| **Elements** | `"apple"`, `"banana"`, `"kiwi"` |
| **Number of elements** | 3 |
| **List size** | 3 |

The **size** and **number of elements** mean the same thing - how many items are in the list.

### What Can Lists Hold?

Lists can store any type of data. Try this:

```python
# Different data types
integers = [10, 20, 30, 40, 50]
floats = [1.5, 2.3, 3.7, 4.1]
strings = ["apple", "banana", "cherry"]
booleans = [True, False, True, False]

print("Integers:", integers)
print("Floats:", floats)
print("Strings:", strings)
print("Booleans:", booleans)
```

## Accessing List Elements: Indexing

Now that you can create lists, you need to know how to access individual items. This is where **indexing** comes in.

### Positive Indexing

**Python** numbers list elements starting from `0`. This is called **zero-based indexing**.

```python
fruits = ["apple", "banana", "kiwi", "durian", "guava", "orange"]
#          0        1         2       3         4        5
```

Copy this code:

```python
fruits = ["apple", "banana", "kiwi", "durian", "guava", "orange"]

print(fruits[0])  # First element
print(fruits[2])  # Third element
print(fruits[5])  # Sixth element
```

Run this code. What do you see?

::: warning COMMON MISTAKE
The first element is at index `0`, not `1`.
:::

### Negative Indexing

**Python** also lets you count from the **end** of the list using negative numbers:

```python
fruits = ["apple", "banana", "kiwi", "durian", "guava", "orange"]
#          -6       -5        -4      -3        -2       -1
```

Try this:

```python
fruits = ["apple", "banana", "kiwi", "durian", "guava", "orange"]

print(fruits[-1])  # Last element
print(fruits[-2])  # Second-to-last element
print(fruits[-6])  # First element (counting from end)
```

Run this code. Notice that:
- `fruits[-1]` gives you the **last** element (`"orange"`)
- `fruits[-2]` gives you the **second-to-last** element (`"guava"`)

::: tip WHEN TO USE NEGATIVE INDEXING
Use `[-1]` when you need the last item but don't know the list size. This is much more common than other negative indices. In practice, you'll rarely use anything beyond `[-1]` or `[-2]`.
:::

### Nested List Indexing

Lists can contain other lists. This is called **nesting**. Try this:

```python
students = [
    ["Ali", 85, 92],
    ["Sara", 90, 88],
    ["Ahmad", 78, 82]
]

# Access the first student's data
print(students[0])  # ['Ali', 85, 92]

# Access Ali's name
print(students[0][0])  # Ali

# Access Sara's second score
print(students[1][2])  # 88
```

Run this code. The pattern is `list[outer_index][inner_index]`.

### The IndexError

What happens if you try to access an index that doesn't exist? Try this:

```python
fruits = ["apple", "banana", "cherry"]
print(fruits[5])  # Only 3 elements, but asking for index 5
```

Run this code. You'll see:

```
IndexError: list index out of range
```

This error means you tried to access a position that doesn't exist in the list.

::: danger PREVENTING IndexError
Always make sure the index you're using is within the valid range. The valid indices for a list with 3 elements are 0, 1, 2 (or -1, -2, -3).
:::

## Modifying Lists

Lists are **mutable**, which means you can change them after creation.

### Changing Elements

You can modify individual elements by assigning a new value to an index:

```python
numbers = [10, 20, 30]
print(numbers)  # [10, 20, 30]

numbers[1] = 25  # Change the second element
print(numbers)  # [10, 25, 30]
```

Try this yourself. Change different indices and see what happens.

## Looping Through a List

To work with every item in a list, you loop through it. There are two ways: **with a counter**, or **for each item**.

### How Many Items: len()

`len()` gives the number of items in a list.

```python
scores = [85, 92, 78, 88]
print(len(scores))
```

```console
$ uv run python labs/lab03/exercise.py
4
```

The positions go from `0` to `len(scores) - 1`, so the last position here is `3`.

### Loop with a Counter

A counter `i` walks through the positions `0, 1, 2, 3`, and `scores[i]` is the item at that position.

<Do>

Copy this into `exercise.py` and run it:

</Do>

<Tabs label="Loop with a counter">
<Tab label="for">

```python
scores = [85, 92, 78, 88]

for i in range(len(scores)):
    print(i, scores[i])
```

</Tab>
<Tab label="while">

```python
scores = [85, 92, 78, 88]

i = 0
while i < len(scores):
    print(i, scores[i])
    i = i + 1
```

</Tab>
</Tabs>

```console
$ uv run python labs/lab03/exercise.py
0 85
1 92
2 78
3 88
```

Both versions are the **same idea** with different syntax: a counter that goes up by one until it reaches `len(scores)`.

Use a counter when you need the **position**, for example to compare an item with the one next to it:

```python
temps = [30, 32, 31, 35]

for i in range(len(temps) - 1):
    if temps[i + 1] > temps[i]:
        print("Day", i + 1, "was warmer than day", i)
```

```console
$ uv run python labs/lab03/exercise.py
Day 1 was warmer than day 0
Day 3 was warmer than day 2
```

::: warning Stop one early
The loop goes to `len(temps) - 1`, not `len(temps)`. On the last day there is no next day, so `temps[i + 1]` would cause an `IndexError`.
:::

### For-Each Loop

A for-each loop gives you each **item** directly, without a counter.

```python
names = ["Ali", "Sara", "Ahmad"]

for item in names:
    print("Hello", item)
```

```console
$ uv run python labs/lab03/exercise.py
Hello Ali
Hello Sara
Hello Ahmad
```

Before you write a for-each loop, always ask: **what is the item, and what is its data type?** If you don't know what the item is, you don't know what you can do with it.

| Loop | Each item is | Data type |
|---|---|---|
| `for item in scores:` | one mark | `int` |
| `for item in names:` | one name | `str` |
| `for item in prices:` | one price | `float` |

This habit matters beyond lists. The for-each loop works on every data structure you will meet, but **the item is not always what you expect**. When you loop over a dictionary in Topic 3, the item is the **key**, not the value.

::: warning Name it item
Call the loop variable `item` (or `element`), not the singular of the list's name. `name` and `names` differ by one letter, and mixing them up is easy and hard to spot:

```python
for name in names:
    print(names)
```

```console
$ uv run python labs/lab03/exercise.py
['Ali', 'Sara', 'Ahmad']
['Ali', 'Sara', 'Ahmad']
['Ali', 'Sara', 'Ahmad']
```

There is no error. It prints the whole list three times, because `names` was typed instead of `name`. With `for item in names:`, the two names look nothing alike.
:::

### Which Loop to Use

| You need | Use |
|---|---|
| Only the items, one by one | For-each loop |
| The position, or the item next to it | Loop with a counter |

## Using Lists Well

**Python** lets you put almost anything in a list. That doesn't mean you should. A list works best for **many of the same thing**, where the position of an item has no special meaning.

### One Kind of Data per List

A list should hold one kind of data: many names, many marks, or many prices. **Python** allows a mix, but a mix causes trouble.

<Do>

Copy this into `exercise.py` and run it:

</Do>

```python
marks = [85, "90", 78]
print(marks[0] + marks[1])
```

```console
$ uv run python labs/lab03/exercise.py
Traceback (most recent call last):
  ...
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

One mark was typed as text, so **Python** can't add it to a number. A list like `["Ali", 20, 3.85]` has the same problem: a name, an age and a GPA can't be treated the same way.

Keep each kind of data in its own list:

```python
names = ["Ali", "Sara", "Ahmad"]
ages = [20, 19, 21]
gpas = [3.85, 3.92, 3.75]
```

::: tip The 3-word test
If you can't describe a list in 3 words, like "student exam marks" or "product prices", it probably isn't one collection.
:::

### Don't Give a Position a Meaning

<Do>

Try this:

</Do>

```python
student = ["Ali", 20, 3.85, "CS101"]
gpa = student[2]
print(gpa)
```

```console
$ uv run python labs/lab03/exercise.py
3.85
```

It works, but only because you remember that position `2` means GPA. Now someone adds a phone number at the front:

```python
student = ["Ali", "012-3456789", 20, 3.85, "CS101"]
gpa = student[2]
print(gpa)
```

```console
$ uv run python labs/lab03/exercise.py
20
```

There's no error, but the answer is wrong: position `2` is now the age. When every position means something different, the data isn't really a list of the same thing.

### Keep Related Lists in Step

Splitting into separate lists fixes both problems. But now position `0` in every list must be the same student, position `1` the next student, and so on.

```python
names = ["Ali", "Sara", "Ahmad"]
gpas = [3.85, 3.92, 3.75]
```

Sara leaves. Someone updates `names` but forgets `gpas`:

```python
names = ["Ali", "Ahmad"]
gpas = [3.85, 3.92, 3.75]
print(names[1], gpas[1])
```

```console
$ uv run python labs/lab03/exercise.py
Ahmad 3.92
```

Ahmad now shows Sara's GPA, and nothing warns you.

::: warning Problem
Every change has to be made in every list, in the same position. This is a sign that a list isn't the best way to keep everything about one student together. In Topic 3 you will meet **dictionaries**, which are made for exactly this.
:::

## Exercise 1: Pixel Brightness Checker <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise1/exercise1.py`.

**Situation:**

An image processing app analyzes a row of pixels stored as grayscale values (0-255, where 0 is black and 255 is white). The app needs to count "bright spots" - pixels that are brighter than BOTH their left and right neighbors.

**Example:**
```
Pixels: [100, 120, 200, 150, 180, 160, 140]
         0    1    2    3    4    5    6

Index 2: brighter than neighbors → Bright spot
Index 4: brighter than neighbors → Bright spot
Count = 2
```

**Task:**

Write a function `count_bright_spots` that takes a list of pixel values and returns the number of bright spots. The first and last pixels are never bright spots, because each has only one neighbour.

## Exercise 2: Subway Station Hop Counter <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise2/exercise2.py`.

**Situation:**

A subway line has stations stored in order in a list. A passenger wants to know how many stops between two stations by name.

If a station name does not exist in the list, return `-1`.

**Example:**
```
Stations: ["Central", "Marina", "Bukit", "Orchard", "Sentosa"]

From "Marina" to "Sentosa"
Marina at index 1, Sentosa at index 4
Stops = 3

From "Marina" to "Unknown"
→ -1 (station name does not exist)
```

**Task:**

Write two functions:
1. `find_station`: takes the list of stations and a station name, and returns that station's position in the list, or `-1` if it doesn't exist
2. `count_stops`: takes the list of stations, a starting station and an ending station, and returns the number of stops between them, or `-1` if either station doesn't exist. It must use `find_station`

## Exercise 3: Cinema Seat Finder <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise3/exercise3.py`.

**Situation:**

A cinema booking system stores seat availability for a row as a list. Each element represents a seat: `0` means empty, `1` means taken. A couple wants to sit together, so the system needs to check if there are two adjacent empty seats anywhere in the row.

**Example:**
```
Row: [1, 0, 0, 1, 0, 1, 0, 0]
      0  1  2  3  4  5  6  7

Adjacent empty pairs found at positions (1,2) and (6,7)
→ True
```

**Task:**

Write a function `has_adjacent_seats` that takes a list of seats and returns `True` if two empty seats are next to each other anywhere in the row, `False` otherwise.

## Exercise 4: Weather Trend Analyzer <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise4/exercise4.py`.

**Situation:**

A weather app tracks daily temperatures. A "warming trend" is detected when the temperature increases for 2 consecutive days (day 2 > day 1 AND day 3 > day 2).

**Example:**
```
Temps: [25, 27, 29, 28, 30, 32, 31]
        0   1   2   3   4   5   6

Days 0-1-2: 25 → 27 → 29 (increasing twice) → Warming trend found
Days 3-4-5: 28 → 30 → 32 (increasing twice) → Warming trend found
```

**Task:**

Write a function `has_warming_trend` that takes a list of daily temperatures and returns `True` if a warming trend exists anywhere in the list, `False` otherwise. A temperature that stays the same is not an increase.

## Exercise 5: Race Overtake Detector <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise5/exercise5.py`.

**Situation:**

A motorsport race tracker records car positions at two checkpoints. Each list contains car numbers in finishing order - index 0 is 1st place, index 1 is 2nd place, and so on.

All cars exist in both checkpoint lists.

**Example 1:**
```
Checkpoint 1: [5, 3, 7, 2, 9]
Checkpoint 2: [5, 7, 3, 2, 9]

Did Car 7 overtake Car 3?
- Before: Car 7 at index 2, Car 3 at index 1 → Car 7 behind
- After:  Car 7 at index 1, Car 3 at index 2 → Car 7 ahead
→ True
```

**Example 2:**
```
Checkpoint 1: [5, 3, 7, 2, 9]
Checkpoint 2: [5, 7, 3, 2, 9]

Did Car 5 overtake Car 3?
→ False (Car 5 was already ahead)
```

**Task:**

Write two functions:
1. `find_position`: takes a checkpoint list and a car number, and returns that car's position in the list
2. `did_overtake`: takes the Checkpoint 1 list, the Checkpoint 2 list, a car number and another car number, and returns `True` if the first car was behind the other car at Checkpoint 1 and ahead of it at Checkpoint 2, `False` otherwise. It must use `find_position`

## Commit and Push Your Work

<Steps>

1. Run all the Lab 3 tests one last time.

2. Commit your work and push it to **GitHub**:

   ```console
   $ git add labs/lab03
   $ git commit -m "Complete Lab 3: Lists"
   $ git push
   ...
      a1b2c3d..e4f5a6b  main -> main
   ```

3. Refresh `github.com/GITHUB-USERNAME/CP125-Class-Repo` in the browser.

   You see the commit message **Complete Lab 3: Lists** on `labs/lab03`.

</Steps>

<!-- Previous Lab 3 (Lists 2: debugger, len/min/max/sum, append), hidden for now.

# Lab 03: Lists 2

## Pull and Update in VS Code

Before starting any lab, you need to make sure that the repo in your **GitHub** is the latest one. [Sync the repo](./pre-lab-01.md#syncing-your-fork) if the `upstream` repo have been updated.

Once the online repo is in-sync, bring those changes down to your PC by clicking `Source Control` and then `...` beside `Changes` and click `Pull`.

<p align="center">
    <img src="/labs/lab-01/lab-1-1.png" alt="drawing" width="400"/>
</p>

## Introduction to the Debugger

Consider the following code. It contains a bug, but finding it by reading alone is difficult.

```python
def find_score_range(scores):
    """Find the highest and lowest scores."""
    highest = scores[0]
    lowest = scores[0]
    
    for i in range(1, len(scores)):
        score = scores[i]
        if score > highest:
            highest = score
        if score < highest:
            lowest = score
    
    return (highest, lowest)

test_scores = [72, 85, 90, 68, 95, 78, 88]
result = find_score_range(test_scores)
print(f"Highest: {result[0]}, Lowest: {result[1]}")
# Expected: Highest: 95, Lowest: 68
# Actual:   Highest: 95, Lowest: 88
```

The output is incorrect. The function reports the lowest score as `88` when it should be `68`. 

The bug exists in a single character. Tracing through this logic manually is error-prone and time-consuming - this is precisely where a **debugger** becomes invaluable.

A debugger allows you to:
- **Step through code line-by-line** and observe execution flow
- **Inspect variable values** at each step
- **Set breakpoints** to pause execution at specific lines
- **Identify exactly where** the logic deviates from expectations


### Using A Debugger

Navigate to `/labs/lab03/exercise1/exercise1.py`

To use a debugger, first you need to set a breakpoint. A breakpoint is a line of code where the debugger will pause execution. To set a breakpoint, click on the left side of the line number. If you try to hover you mouse over the area, you will see some red dot highlight appear.


Set a breakpoint on the line number as below.

<p align="center">
    <img src="/labs/lab-04/lab-4-1.png" alt="drawing" width="400"/>
</p>

Where should you set a breakpoint? Recall that Python read the program top to bottom. Putting the breakpoint at the first line inside a function allow you to "hang" the program at the start of the function. This allow you to see the how the whole function works.

However, if later on, when you know how to use the debugger properly, if you have determine that you only care on how the bottom part of the function works, then you can put the breakpoint a little lower.

For now we put it at the top of the function.

Next, on your VS Code sidebar, click on the rub and bug icon. Then proceed to click `Show automatic Python configurations`

<p align="center">
    <img src="/labs/lab-04/lab-4-2.png" alt="drawing" width="300"/>
</p>

This will promt you for configurations, choose the top one, the one named after your repo, which in this example is `cp125-class-repo`

<p align="center">
    <img src="/labs/lab-04/lab-4-3.png" alt="drawing" width="400"/>
</p>

Now that we have set up our debugger, we can use it . Finishing the configurations will automatically trigger the debugger. But in the case that it doenst, click the run debugger button as below. Next time you want to run the debugger, you can also the button to run the debugger.

<p align="center">
    <img src="/labs/lab-04/lab-4-4.png" alt="drawing" width="300"/>
</p>

Once the debugger is running, you can see a floating bar at the top of the code to control the debugger. You can also see that the line of which you set a breakpoint now is colour yellow. You have "hang" or stop the program at the breakpoint. 

The yellow line indicate the current code that is now being executed.

<p align="center">
    <img src="/labs/lab-04/lab-4-5.png" alt="drawing" width="400"/>
</p>

Try clicking the blue downward arrow to move the program.

<p align="center">
    <img src="/labs/lab-04/lab-4-6.png" alt="drawing" width="200"/>
</p>

You will notice that the yellow highlight has moved to the next line. This indicates that the debugger has successfully executed the previous line and is now paused, waiting to run the currently highlighted instruction. 

<p align="center">
    <img src="/labs/lab-04/lab-4-7.png" alt="drawing" width="400"/>
</p>

However, moving the code line by line is useless if you dont know the state of the program. 

What is the state of a program? State of the program is the value of the variable at any time during program execution. 

To see the state of the program, look that the left side of VS Code, you will see a section called `Variables`. Currently because we only go the second line of the program, only two variable have been declared, `scores` which is the passed argument and `highest` the line of code insdie the function. 

Remember, the highlighted line is the line that is about to be executed, not executed yet. Thats why the variable `lowest`, at this moment in the program, hasnt been declared yet.

<p align="center">
    <img src="/labs/lab-04/lab-4-8.png" alt="drawing" width="400"/>
</p>



To stop the debugger, click the red square icon in the floating bar. 



## Exercise 1: Find the Bug <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise1/exercise1.py`.

Using the debugger, find and fix the bug in the `find_score_range` function shown earlier.

**Your Task:**

1. Use the debugger to step through the code line-by-line
2. Observe the values of `highest` and `lowest` as the loop iterates
3. Identify where the logic goes wrong
4. Fix the bug so the function correctly returns for the test case

::: tip

Eventhough some of you might be able to find the bug just by reading it. It is still highly recommended to use the debugger to train you skill as this is the first time you are using it.

:::

---

## Exercise 2: Grade Calculator <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise2/exercise2.py`.

**Situation:**

A teacher records exam scores for a class. At the end of the semester, they need a summary report showing the class average, how many students passed (scored 60 or above), and how many failed.

**Given:**
- Scores: `[85, 92, 58, 74, 66, 91]`
- Passing mark: `60`

**Task:**

Write a program that calculates and returns the average score, the count of passing students, and the count of failing students.

**Expected:** Average `77.7`, Passing `5`, Failed `1`

**Your Task:**

1. Run the code and observe the incorrect output
2. Use the debugger to step through each function
3. Find and fix the bugs



## Exercise 3: Inventory Tracker <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise3/exercise3.py`.

**Situation:**

A warehouse manager needs to monitor stock levels. Each product has a quantity in stock and a unit price. The manager needs to know the total value of all inventory, identify which items are running low (below 10 units), and calculate how much it would cost to restock those low items with 20 additional units each.

**Given:**
- Quantities: `[50, 5, 100, 3, 25]`
- Prices per unit: `[10.00, 25.00, 5.00, 50.00, 15.00]`
- Low stock threshold: `10`
- Restock amount: `20` units per low item

**Task:**

Write a program that calculates the total inventory value, finds the positions (indices) of low-stock items, and calculates the total cost to restock all low-stock items.

**Expected:** Total value `$1650.00`, Low stock at indices `[1, 3]`, Restock cost `$1500.00`

**Your Task:**

1. Run the code and observe the incorrect output
2. Use the debugger to step through each function
3. Find and fix the bugs

---

## List Functions

Python provides built-in functions that work directly on lists. These save you from writing loops for common operations.

### Getting List Size with len()

The `len()` function returns how many elements are in a list.

```python
scores = [85, 92, 78, 88, 95]
count = len(scores)
print(f"Number of scores: {count}")  # Output: 5
```

### Finding Extremes with min() and max()

The `min()` function returns the smallest value, `max()` returns the largest.

```python
temperatures = [28, 32, 25, 35, 30]

lowest = min(temperatures)
highest = max(temperatures)

print(f"Lowest: {lowest}")   # Output: 25
print(f"Highest: {highest}") # Output: 35
```

### Adding Values with sum()

The `sum()` function adds all numeric values in a list.

```python
prices = [19.99, 24.50, 15.00, 32.00]
total = sum(prices)
print(f"Total: ${total:.2f}")  # Output: $91.49
```

### Combining Functions

These functions work together for common calculations:

```python
scores = [85, 92, 78, 88, 95]

total = sum(scores)
count = len(scores)
average = total / count

print(f"Average: {average}")  # Output: 87.6
```


## Exercise 4: Split Performance Analyzer <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise4/exercise4.py`.

**Situation:**

A running coach tracks lap times for athletes. To evaluate pacing strategy, the coach compares the athlete's **first half** performance to their **second half**. An athlete "faded" if their second half average time is worse (higher) than their first half average.

If the number of laps is odd, the **first half includes the middle lap** (first half is larger).

**Example:**
```
Lap times: [60, 62, 61, 63, 65, 68, 70, 72]

First half: [60, 62, 61, 63] → Average: 61.5
Second half: [65, 68, 70, 72] → Average: 68.75

Second half average (68.75) > First half average (61.5)
→ Athlete faded → Return True
```

**Example (odd length):**
```
Lap times: [50, 55, 60, 65, 70]

First half: [50, 55, 60] → Average: 55.0
Second half: [65, 70] → Average: 67.5

→ Athlete faded → Return True
```

**Task:**

Write functions that:
1. Split the lap times into first and second halves (first half is larger if odd)
2. Calculate the average for each half
3. Return `True` if the athlete faded, `False` if they finished strong

---

## Building Lists with append()

So far you've created lists with values already inside. But what if you need to build a list piece by piece?

### The append() Method

The `append()` method adds an element to the end of a list.

```python
fruits = ["apple", "banana"]
print(fruits)  # ['apple', 'banana']

fruits.append("cherry")
print(fruits)  # ['apple', 'banana', 'cherry']

fruits.append("durian")
print(fruits)  # ['apple', 'banana', 'cherry', 'durian']
```

Notice the dot notation: `fruits.append()`. This is a **method** - a function that belongs to the list.

### Building Lists with Loops

The real power of `append()` comes when combined with loops. Start with an empty list and add items based on conditions.

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = []

for num in numbers:
    if num % 2 == 0:
        evens.append(num)

print(evens)  # [2, 4, 6, 8, 10]
```

This pattern is extremely common:
1. Start with an empty list
2. Loop through data
3. If condition is met, append to the list

### Another Example: Filtering Scores

```python
all_scores = [45, 82, 67, 91, 55, 78, 88]
passing_scores = []

for score in all_scores:
    if score >= 60:
        passing_scores.append(score)

print(f"Passing scores: {passing_scores}")  # [82, 67, 91, 78, 88]
print(f"Count: {len(passing_scores)}")      # 5
```

Copy this code and run it. Try changing the passing threshold to 70 and see what happens.

## Exercise 5: Momentum Tracker <Badge type="warning" text="Task" />

Navigate to `/labs/lab03/exercise5/exercise5.py`.

**Situation:**

A stock analysis tool identifies "momentum days" - days where BOTH conditions are met:
1. The price increased from the previous day
2. The increase was LARGER than the previous day's increase

The system builds a list of indices for all momentum days.

**Example:**
```
Prices: [100, 102, 105, 107, 106, 108, 112, 114]
Changes:     [+2,  +3,  +2,  -1,  +2,  +4,  +2]

Day 2 (index 2): Change +3, Previous change +2
  → Positive AND bigger than previous → Momentum day

Day 5 (index 5): Change +2, Previous change -1
  → Positive AND bigger than previous → Momentum day

Day 6 (index 6): Change +4, Previous change +2
  → Positive AND bigger than previous → Momentum day

Momentum days: [2, 5, 6]
```

**Task:**

Write functions that:
1. Calculate the price change for a given day
2. Determine if a specific day is a momentum day
3. Build and return a list of all momentum day indices



## Commit and Push Your Work

After completing all exercises, save all your files and commit them to your repository.

Use **VS Code**'s source control panel to stage your changes, add a meaningful commit message like "Complete Lab 3: Lists 2", and push your changes to **GitHub**. Check your repository online to ensure all files have been uploaded successfully.

-->
