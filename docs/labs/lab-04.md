---
outline: deep
title: Lab 4 - Lists 2
---

# Lab 04: Lists 2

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

## Built-in List Functions

**Python** has functions that already loop through a list for you. You give them the list, and they give back one answer.

<Do>

Open `exercise.py` in `/labs/lab04/`, copy this in and run it:

</Do>

```python
temperatures = [31, 28, 34, 29, 33]
print(len(temperatures))
print(min(temperatures))
print(max(temperatures))
print(sum(temperatures))
```

```console
$ uv run python labs/lab04/exercise.py
5
28
34
155
```

| Function | Gives back |
|---|---|
| `len(list)` | how many items |
| `min(list)` | the smallest item |
| `max(list)` | the largest item |
| `sum(list)` | all the items added up |

### Combining Them: the Average

The average is the total divided by how many items there are.

<Do>

Add this line under the others and run it again:

</Do>

```python
print(sum(temperatures) / len(temperatures))
```

```console
$ uv run python labs/lab04/exercise.py
5
28
34
155
31.0
```

### When They Fail

These functions need a list with **one kind of data**, and they need at least one item.

<Do>

Replace the code with this and run it:

</Do>

```python
marks = [85, "90", 78]
print(sum(marks))
```

```console
$ uv run python labs/lab04/exercise.py
Traceback (most recent call last):
  ...
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

This is the **one kind of data per list** rule from Lab 3 again. `min()` and `max()` crash the same way.

Now try an empty list:

```python
marks = []
print(sum(marks))
print(max(marks))
```

```console
$ uv run python labs/lab04/exercise.py
0
Traceback (most recent call last):
  ...
ValueError: max() iterable argument is empty
```

| Function | On an empty list |
|---|---|
| `len([])` | `0` |
| `sum([])` | `0` |
| `min([])`, `max([])` | `ValueError` |
| `sum([]) / len([])` | `ZeroDivisionError`, because it divides by `0` |

::: warning Check for an empty list first
Before using `min()`, `max()` or an average, check `if len(marks) == 0:` and decide what to return.
:::

## Building a List with append()

So far every list was typed in full. Often you build a list while the program runs: start with an empty list, and add items one at a time.

`append()` adds one item to the **end** of a list.

<Do>

Replace the code with this and run it:

</Do>

```python
marks = [45, 82, 67, 91, 55]
passed = []

for item in marks:
    if item >= 60:
        passed.append(item)

print(passed)
print(len(passed))
```

```console
$ uv run python labs/lab04/exercise.py
[82, 67, 91]
3
```

<Steps>

1. `passed = []` starts as an empty list.

2. The loop looks at each `item` in `marks`.

3. Only an `item` that passes the `if` is added to `passed`.

</Steps>

::: tip The pattern
Empty list → loop → `if` → `append`. You will use this in almost every program that picks items out of a list.
:::

`append()` is written after the list name with a dot: `passed.append(item)`. A function that belongs to a list like this is called a **method**.

## List Operators: +, * and in

Lists can be joined, repeated and searched with operators.

<Do>

Replace the code with this and run it:

</Do>

```python
morning = ["Ali", "Sara"]
evening = ["Abu"]
everyone = morning + evening
print(everyone)
print(morning)

seats = [0] * 5
print(seats)

print("Abu" in everyone)
print("Siti" in everyone)
print("Siti" not in everyone)
```

```console
$ uv run python labs/lab04/exercise.py
['Ali', 'Sara', 'Abu']
['Ali', 'Sara']
[0, 0, 0, 0, 0]
True
False
True
```

| Operator | What it does | Changes the original? |
|---|---|---|
| `a + b` | joins two lists into a new list | No |
| `[0] * 5` | repeats the list 5 times into a new list | No |
| `x in a` | `True` if `x` is in the list | No |
| `x not in a` | `True` if `x` is not in the list | No |

`morning` is still `['Ali', 'Sara']` after `+`, because `+` makes a **new** list.

`[0] * 5` is the quick way to make a list of counters, one for each thing you want to count.

### + vs append()

`+` and `append()` both make a list longer, but they work differently.

<Tabs label="+ vs append">
<Tab label="+ without saving">

```python
marks = [1, 2]
marks + [3]
print(marks)
```

```console
[1, 2]
```

The new list was made and thrown away, because it wasn't saved.

</Tab>
<Tab label="append a list">

```python
marks = [1, 2]
marks.append([3, 4])
print(marks)
```

```console
[1, 2, [3, 4]]
```

`append()` adds **one** item, so the whole list `[3, 4]` goes in as one item.

</Tab>
<Tab label="+ and save">

```python
marks = [1, 2]
marks = marks + [3, 4]
print(marks)
```

```console
[1, 2, 3, 4]
```

</Tab>
</Tabs>

::: warning Both sides must be lists
`[1] + 3` crashes with `TypeError: can only concatenate list (not "int") to list`. Write `[1] + [3]`.
:::

## Test Your Exercises

Each exercise has its own test file. Run the tests after you finish each exercise, and fix your code until they pass.

## Exercise 1: Above the Class Average <Badge type="warning" text="Task" />

Navigate to `/labs/lab04/exercise1/exercise1.py`.

**Situation:**

A lecturer wants to know how many students scored **above** the class average. A mark equal to the average does not count.

**Example:**

| Input | Output |
|---|---|
| `[60, 80, 70, 90]` | `2` |
| `[50, 50, 50]` | `0` |
| `[40, 100, 70]` | `1` |
| `[]` | `0` |

**Task:**

Write a function `count_above_average` that takes a list of marks and returns how many marks are above the average. An empty list returns `0`.

## Exercise 2: Judges' Final Score <Badge type="warning" text="Task" />

Navigate to `/labs/lab04/exercise2/exercise2.py`.

**Situation:**

In a competition, the judges give their scores. To keep it fair, the **highest** score and the **lowest** score are thrown out. The final score is the average of the scores left.

At least 3 scores are needed. With fewer than 3, the final score is `0`.

**Example:**

| Input | Output |
|---|---|
| `[7, 9, 8, 10, 6]` | `8.0` |
| `[5, 9, 9]` | `9.0` |
| `[8, 9]` | `0` |

**Task:**

Write a function `calculate_final_score` that takes a list of scores and returns the final score.

## Exercise 3: Tanks to Refill <Badge type="warning" text="Task" />

Navigate to `/labs/lab04/exercise3/exercise3.py`.

**Situation:**

A fuel station has several tanks of the same size. Each tank's level is stored in a list in tank order. A tank must be refilled when it is **below a quarter** of its capacity.

**Example:**

| Input | Output |
|---|---|
| `[300, 40, 900, 100]`, `1000` | `[1, 3]` |
| `[500, 600]`, `1000` | `[]` |
| `[10, 249, 250]`, `1000` | `[0, 1]` |

**Task:**

Write a function `get_tanks_to_refill` that takes a list of tank levels and the capacity of one tank, and returns a list of the **positions** of the tanks that must be refilled.

## Exercise 4: Class Rep Election <Badge type="warning" text="Task" />

Navigate to `/labs/lab04/exercise4/exercise4.py`.

**Situation:**

A class votes for its class rep. The candidates are numbered from `1`. Each vote is stored as the candidate's number. A candidate wins straight away if they get **more than half** of all the votes.

**Example:**

| Input | Votes per candidate | Majority |
|---|---|---|
| `[1, 3, 1, 2, 1]`, `3` | `[3, 1, 1]` | `True` |
| `[1, 2, 1, 2]`, `2` | `[2, 2]` | `False` |
| `[2, 2]`, `4` | `[0, 2, 0, 0]` | `True` |

**Task:**

Write two functions:
1. `count_votes`: takes the list of votes and the number of candidates, and returns a list of how many votes each candidate got, in candidate order
2. `has_majority`: takes the list of votes and the number of candidates, and returns `True` if any candidate got more than half of all the votes, `False` otherwise. It must use `count_votes`

## Exercise 5: Unique Visitors <Badge type="warning" text="Task" />

Navigate to `/labs/lab04/exercise5/exercise5.py`.

**Situation:**

A museum records the name of every visitor, one list for Saturday and one for Sunday. Some people visit on both days, and some sign in more than once. The museum wants to know how many **different** people visited over the weekend.

**Example:**

| Input | Output |
|---|---|
| `["Ali", "Sara"]`, `["Sara", "Abu"]` | `3` |
| `["Ali", "Ali"]`, `[]` | `1` |
| `[]`, `[]` | `0` |

**Task:**

Write a function `count_unique_visitors` that takes the Saturday list and the Sunday list, and returns the number of different people who visited.

## Holiday Homework: Exercises 6 to 8 <Badge type="danger" text="Submit" />

Exercises 6, 7 and 8 are your **holiday homework**.

1. Create **one** file called `exercise-6-7-8.py` in `/labs/lab04/`.
2. Write the functions for all three exercises in that file.
3. Upload the file to the Google Form for your class:

   | Class | Submission link |
   |---|---|
   | C01 | [Submit here](https://forms.gle/b4G3wz7gY6DEe1WV8) |
   | C02 | [Submit here](https://forms.gle/3qtLPEBGJNeBxoqj8) |
   | C03 | [Submit here](https://forms.gle/x4t2urqzUM5yuVJF7) |

4. Fill in all the required information in the form.

Make sure the file runs without errors before you submit it.

### Exercise 6: Overdraft Days <Badge type="warning" text="Task" />

**Situation:**

A bank account starts with a balance. Each day there is **one transaction**: a positive number is money in, and a negative number is money out. The transactions are stored in a list in day order, so position `0` is the first day.

The bank wants to know every day the account ends **below zero** after that day's transaction.

**Example:**

| Input | Output |
|---|---|
| `100`, `[-50, -80, -10, 200, -300]` | `[1, 2, 4]` |
| `50`, `[20, -10]` | `[]` |
| `0`, `[-1, 1, -1]` | `[0, 2]` |

**Task:**

Write a function `find_overdraft_days` that takes the starting balance and the list of transactions, and returns a list of the positions of the days that end with the balance below zero.

### Exercise 7: Longest Dry Spell <Badge type="warning" text="Task" />

**Situation:**

A weather station records the rainfall in mm, **one reading per day**. A day with `0` rainfall is a dry day. A **dry spell** is a run of dry days in a row.

The farmers want to know the length of every dry spell, and the longest one.

**Example:**

| Input | Dry spells | Longest |
|---|---|---|
| `[0, 0, 5, 0, 0, 0, 2, 0]` | `[2, 3, 1]` | `3` |
| `[0, 4, 0, 0]` | `[1, 2]` | `2` |
| `[0, 0, 0]` | `[3]` | `3` |
| `[1, 2]` | `[]` | `0` |

**Task:**

Write two functions:
1. `get_dry_spells`: takes the list of rainfall readings, and returns a list of the length of each dry spell, in order
2. `find_longest_dry_spell`: takes the list of rainfall readings, and returns the length of the longest dry spell, or `0` if there are no dry days. It must use `get_dry_spells`

### Exercise 8: Personal Bests <Badge type="warning" text="Task" />

**Situation:**

A runner records each race time in seconds, in race order. A race is a **personal best** only if its time is lower than **every** race before it, not just the one before. The first race always counts as a personal best. A time equal to the best so far does not count.

**Example:**

| Input | Output |
|---|---|
| `[60, 50, 55, 52]` | `[0, 1]` |
| `[60, 58, 59, 55, 55, 57]` | `[0, 1, 3]` |
| `[50, 52, 54]` | `[0]` |
| `[]` | `[]` |

**Task:**

Write a function `find_personal_bests` that takes the list of race times, and returns a list of the positions of the races that set a personal best.

## Commit and Push Your Work

<Steps>

1. Run all the Lab 4 tests one last time.

2. Commit your work and push it to **GitHub**:

   ```console
   $ git add labs/lab04
   $ git commit -m "Complete Lab 4: Lists 2"
   $ git push
   ...
      a1b2c3d..e4f5a6b  main -> main
   ```

3. Refresh `github.com/GITHUB-USERNAME/CP125-Class-Repo` in the browser.

   You see the commit message **Complete Lab 4: Lists 2** on `labs/lab04`.

</Steps>
