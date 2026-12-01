---
outline: deep
title: Lab 2 - Functions 2
---

# Lab 02: Functions 2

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

## Factorization: Don't Repeat Yourself

In programming, **factorization** means taking code that repeats, writing it once as a function, and calling that function instead. The idea comes straight from maths.

### Factorizing in Maths

You already factorize in maths. Look at this expression:

$$4x + 4y + 4z$$

The $4$ appears in every term. Factorizing takes it out and writes it **once**:

$$4x + 4y + 4z = 4(x + y + z)$$

Only the parts that are different, $x$, $y$ and $z$, stay inside the brackets. Both sides give the same answer. The right side just doesn't repeat itself.

### Factorizing Code

Code repeats in the same way. To find the area of three circles you might write `3.14159 * 5 * 5`, `3.14159 * 10 * 10` and `3.14159 * 7 * 7`. The formula is the same every time; only the radius changes.

So factorize it: take the formula out and write it once, as a function. Only the radius stays behind, as the argument.

<FactorDiagram num="2.1" caption="Factorizing in maths and in code. Blue is the same every time and is written once. Orange is different each time and stays inside the brackets." />

| In maths | In code |
|---|---|
| The common factor, $4$ | The function body, `3.14159 * radius * radius` |
| The parts that differ, $x$, $y$, $z$ | The arguments, `5`, `10`, `7` |
| $4(x + y + z)$ writes the $4$ once | `calculate_circle_area` holds the formula once |
| Same value as before factorizing | Same output as before factorizing |

::: tip Why factorize?
If the $4$ becomes a $5$, you change one number in $4(x + y + z)$, not three. In the same way, if you need a more precise value of pi, you change one line in the function, not every calculation.
:::

### Identifying Repetition

Look for these signs that indicate you need factorization:
1. You're copy-pasting code blocks
2. The same calculation appears multiple times
3. Only the values change, but the logic stays the same

An e-hailing app works out every fare the same way: a RM3.00 base fare, plus RM0.80 for every km.

<Do>

Copy this into `exercise.py` and run it:

</Do>

```python
# Trip 1
distance1 = 5
fare1 = 3.00 + 0.80 * distance1
print(f"Trip 1 ({distance1} km): RM{fare1:.2f}")

# Trip 2
distance2 = 12
fare2 = 3.00 + 0.80 * distance2
print(f"Trip 2 ({distance2} km): RM{fare2:.2f}")

# Trip 3
distance3 = 8
fare3 = 3.00 + 0.80 * distance3
print(f"Trip 3 ({distance3} km): RM{fare3:.2f}")
```

```console
$ uv run python labs/lab02/exercise.py
Trip 1 (5 km): RM7.00
Trip 2 (12 km): RM12.60
Trip 3 (8 km): RM9.40
```

Notice how `3.00 + 0.80 * distance` appears three times? Only the distance changes. This is a perfect candidate for factorization.

### Refactoring with Functions

Refactoring means improving code structure without changing what it does.

<Do>

Replace the code above with this factorized version and run it:

</Do>

```python
def calculate_fare(distance):
    base_fare = 3.00
    rate_per_km = 0.80
    return base_fare + rate_per_km * distance

# Now the fare is worked out in one place and reused
print(f"Trip 1 (5 km): RM{calculate_fare(5):.2f}")
print(f"Trip 2 (12 km): RM{calculate_fare(12):.2f}")
print(f"Trip 3 (8 km): RM{calculate_fare(8):.2f}")
```

```console
$ uv run python labs/lab02/exercise.py
Trip 1 (5 km): RM7.00
Trip 2 (12 km): RM12.60
Trip 3 (8 km): RM9.40
```

The output is the same. The benefits are immediate:
- If you need 100 trips, you just call the function 100 times
- If the rate goes up to RM0.90 per km, you change only one line
- The code is shorter and easier to read

## Single Responsibility Principle

Each function should have **one** clear job. When a function tries to do too many things, it becomes difficult to understand, test, and modify.

### Recognizing Multiple Responsibilities

A function has multiple responsibilities if it:
- Gets input AND processes it AND displays output
- Performs multiple unrelated calculations
- Makes decisions AND displays results

<Do>

Copy this into `exercise.py`, run it, and type a name and a score when asked:

</Do>

```python
def process_student():
    # Responsibility 1: Getting input
    name = input("Enter student name: ")
    score = int(input("Enter score: "))

    # Responsibility 2: Making decision
    if score >= 50:
        status = "Pass"
    else:
        status = "Fail"

    # Responsibility 3: Displaying output
    print(f"Student: {name}")
    print(f"Score: {score}")
    print(f"Status: {status}")

# Run the function
process_student()
```

```console
$ uv run python labs/lab02/exercise.py
Enter student name: Ali
Enter score: 72
Student: Ali
Score: 72
Status: Pass
```

This function does three completely different jobs. What if you want to change how pass/fail is determined but keep the same input method? You'd have to dig through all the code.

### Splitting Responsibilities

Give each job its own function. Every function does one thing and gives back **one** value.

<Do>

Replace the code in `exercise.py` with this and run it:

</Do>

```python
def get_name():
    return input("Enter student name: ")


def get_score():
    return int(input("Enter score: "))


def determine_status(score):
    if score >= 50:
        return "Pass"
    else:
        return "Fail"


def display_results(name, score, status):
    print(f"Student: {name}")
    print(f"Score: {score}")
    print(f"Status: {status}")


name = get_name()
score = get_score()
status = determine_status(score)
display_results(name, score, status)
```

```console
$ uv run python labs/lab02/exercise.py
Enter student name: Ali
Enter score: 72
Student: Ali
Score: 72
Status: Pass
```

The output is the same, but now each function has one clear job:

| Function | Its one job |
|---|---|
| `get_name()` | Asks for the student's name |
| `get_score()` | Asks for the score |
| `determine_status()` | Decides pass or fail |
| `display_results()` | Shows the result |

If the passing mark changes to 60, you only change `determine_status()`. The other functions stay exactly as they are.

::: tip The 5-word test
If you can't describe what a function does in 5 words or less, it probably does too much and should be split.
:::

## Exercise 1: Mall Parking <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise1/exercise1.py`.

</Do>

**Situation:**

A shopping mall charges for parking based on how long a car stays:

| Time parked | Fee |
|---|---|
| 15 minutes or less | Free |
| First hour | RM3.00 |
| Every extra hour, or part of an hour | RM2.00 |
| Most a car pays in one visit | RM20.00 |

The mall's program already works, but every car is handled by one long block that does everything at once: it turns the entry and exit times into minutes, works out the fee, and prints the ticket. The block is then copied for every car.

**Task:**

Break the code into functions that each do **one job**. You only need to write **two** functions:

| Function | What goes in | What comes back |
|---|---|---|
| `time_to_minutes` | A time of day, as its **hour** and its **minute**. For 8:50, the hour is `8` and the minute is `50` | That time counted in **minutes from midnight**: 8:50 is `8 × 60 + 50 = 530` |
| `calculate_parking_fee` | How many minutes the car was parked | The fee in RM, following the table above |

For every car, the program should then:

1. Use `time_to_minutes` twice: once for the entry time and once for the exit time.
2. Subtract the two to get the minutes parked.
3. Give the minutes parked to `calculate_parking_fee`.
4. Print the ticket, exactly as before.

::: info Only two jobs are factorized
You are **not** turning everything into functions. Only these two jobs move into functions. The car details, the subtraction and the `print` stay in the main program, once for each car.
:::

The program must still print exactly the same output.

## Exercise 2: Kedai Order <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise2/exercise2.py`.

</Do>

**Situation:**

A kedai takes delivery orders. The bill is worked out in two steps.

First, the discount on the order:

| Order amount | Discount |
|---|---|
| RM200 or more | 15% |
| RM100 or more | 10% |
| RM50 or more | 5% |
| Below RM50 | None |

Then, the delivery fee on the amount after the discount:

| Amount after discount | Delivery fee |
|---|---|
| RM80 or more | Free |
| Below RM80, up to 5 km | RM5.00 |
| Below RM80, more than 5 km | RM5.00 + RM1.50 for every km after 5 km |

The program already works, but each order is one long block that works out the discount, the delivery fee and the total all together, copied for every order.

**Task:**

Break the code into functions that each do **one job**. You only need to write **two** functions:

| Function | What goes in | What comes back |
|---|---|---|
| `calculate_discount` | The order amount (price × quantity) | The **discount** in RM, not the amount after the discount. For RM105.00 it is `10.50` |
| `calculate_delivery_fee` | The amount **after** the discount, and the distance in km | The delivery fee in RM, following the second table |

For every order, the program should then:

1. Work out the order amount (price × quantity).
2. Give it to `calculate_discount`, and take the discount away from the order amount.
3. Give the amount after the discount and the distance to `calculate_delivery_fee`.
4. Add the delivery fee to get the total, and print it, exactly as before.

::: info Only two jobs are factorized
You are **not** turning everything into functions. Only the discount rule and the delivery rule move into functions. The order details, the adding and subtracting, and the `print` stay in the main program, once for each order.
:::

The program must still print exactly the same output.

## Chaining Functions

A function can call **other functions inside its own body**. It hands them values, gets their results back, and uses those results to do its own job. This is called **chaining**. Think of a manager who doesn't do every task alone: they pass each part to the right person and put the answers together.

### One Job Each

A teacher wants a comment for every test, worked out in three steps: score → percentage → grade → comment. Each step is its own function.

<Do>

Replace everything in `exercise.py` with this:

</Do>

```python
def calculate_percentage(score, full_marks):
    return score / full_marks * 100


def get_grade(percentage):
    if percentage >= 80:
        return "A"
    elif percentage >= 65:
        return "B"
    elif percentage >= 50:
        return "C"
    else:
        return "F"


def get_comment(grade):
    if grade == "A":
        return "Excellent"
    elif grade == "B":
        return "Good"
    elif grade == "C":
        return "Pass"
    else:
        return "Try again"
```

### A Function That Calls Functions

`make_report` does the whole job by calling the three functions inside its body. The value each one returns is passed on to the next.

<Do>

Add `make_report` under the other three functions, then the two calls at the bottom, and run it:

</Do>

```python
def make_report(score, full_marks):
    percentage = calculate_percentage(score, full_marks)
    grade = get_grade(percentage)
    return get_comment(grade)


print(make_report(42, 50))
print(make_report(30, 50))
```

```console
$ uv run python labs/lab02/exercise.py
Excellent
Pass
```

Follow the value inside `make_report(42, 50)`:

| Line in `make_report` | Calls | Gets back |
|---|---|---|
| `percentage = calculate_percentage(score, full_marks)` | `calculate_percentage(42, 50)` | `84.0` |
| `grade = get_grade(percentage)` | `get_grade(84.0)` | `"A"` |
| `return get_comment(grade)` | `get_comment("A")` | `"Excellent"` |

`make_report` then returns `"Excellent"` to the line that called it, and `print` shows it. From the outside, you only call **one** function; the chain happens inside it.

::: tip Watch it in the debugger
Put a breakpoint on `print(make_report(42, 50))` and keep clicking **Step Into**. The yellow line jumps into `make_report`, then into each function it calls, and back again.
:::

### The Order Python Runs It

A function can call another function that is defined **further down** the file. Here, `make_report` uses all three functions, but it comes first.

<Do>

Replace everything in `exercise.py` with this and run it:

</Do>

```python:line-numbers
def make_report(score, full_marks):
    percentage = calculate_percentage(score, full_marks)
    grade = get_grade(percentage)
    return get_comment(grade)


def calculate_percentage(score, full_marks):
    return score / full_marks * 100


def get_grade(percentage):
    if percentage >= 80:
        return "A"
    elif percentage >= 65:
        return "B"
    elif percentage >= 50:
        return "C"
    else:
        return "F"


def get_comment(grade):
    if grade == "A":
        return "Excellent"
    elif grade == "B":
        return "Good"
    elif grade == "C":
        return "Pass"
    else:
        return "Try again"


print(make_report(42, 50))
print(make_report(30, 50))
```

```console
$ uv run python labs/lab02/exercise.py
Excellent
Pass
```

It works, even though line 2 uses `calculate_percentage` before line 7 defines it. This is the order **Python** really runs the file:

<Timeline>
<TimelineItem date="Lines 1–4" title="Read def make_report">

**Python** remembers `make_report`. It does **not** run its body, so it does not look for `calculate_percentage` yet.

</TimelineItem>
<TimelineItem date="Lines 7–30" title="Read the other three defs">

**Python** remembers `calculate_percentage`, `get_grade` and `get_comment`. Now all four functions exist.

</TimelineItem>
<TimelineItem date="Line 33" title="Call make_report(42, 50)">

Only now does the body of `make_report` run, with `score = 42` and `full_marks = 50`.

</TimelineItem>
<TimelineItem date="Lines 2–4" title="Run the chain">

`calculate_percentage` gives back `84.0`, `get_grade` gives back `"A"`, and `get_comment` gives back `"Excellent"`. All three exist by now, so every call works.

</TimelineItem>
<TimelineItem date="Line 33" title="Back to print">

`make_report` returns `"Excellent"`, and `print` shows it. Line 34 does the same with `30, 50` and prints `Pass`.

</TimelineItem>
</Timeline>

What matters is not where a function is **written**, but whether it is defined by the time the call **runs**.

<Do>

Move the line `print(make_report(42, 50))` up so it sits just below `make_report` (before line 7), and run it again:

</Do>

```console
$ uv run python labs/lab02/exercise.py
Traceback (most recent call last):
  ...
NameError: name 'calculate_percentage' is not defined
```

This time the call runs **before** **Python** has reached the `def` of `calculate_percentage`, so the chain breaks at its first link. Move the line back to the bottom.

::: tip Where to put the calls
Put all your `def`s first and your calls at the bottom of the file. Then every function exists before anything runs, in any order you like.
:::

### A Broken Link

Chaining only works if every function **returns** its result.

<Do>

In `get_grade`, change `return "A"` to `print("A")` and run it again:

</Do>

```console
$ uv run python labs/lab02/exercise.py
A
Try again
Pass
```

There's no error, but the first answer is wrong. `get_grade` printed `A` and gave back `None`, so `get_comment` received `None` and said `"Try again"`. One function that prints instead of returning breaks the whole chain, without a word.

::: warning Problem
A broken chain doesn't always crash. It can quietly give the wrong answer. If a chain gives a strange result, use the debugger to follow the value from one function to the next.
:::

## Exercise 3: Global Shipping Quoter <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise3/exercise3.py`.

</Do>

**Situation:**

A shipping firm calculates delivery costs based on weight and destination:

| Charge | Rate |
|---|---|
| Domestic | RM5.00 per kg |
| International | RM15.00 per kg |
| Express Surcharge | Flat RM10.00 if the user selects "Express Delivery" |

**Task:**

Write functions that work together to calculate and return the final shipping quote.

## Exercise 4: Rectangle Collision <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise4/exercise4.py`.

</Do>

**Situation:**

A game engine needs to detect if two objects (rectangles) have crashed into each other.

**Task:**

Write a function `check_collision(x1, y1, w1, h1, x2, y2, w2, h2)` that returns `True` if the rectangles overlap, `False` if they don't.

| Parameter | Meaning |
|---|---|
| `x1, y1` | Top-left coordinate of Rectangle 1 |
| `w1, h1` | Width and height of Rectangle 1 |
| `x2, y2` | Top-left coordinate of Rectangle 2 |
| `w2, h2` | Width and height of Rectangle 2 |

::: tip Hint
It is easier to check when they **DON'T** overlap:
- Rect 1 is too far to the Left of Rect 2
- Rect 1 is too far to the Right of Rect 2
- Rect 1 is too high above Rect 2
- Rect 1 is too low below Rect 2

If NONE of these are true, they must be touching!
:::

## Exercise 5: ATM Request Processor <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise5/exercise5.py`.

</Do>

**Situation:**

A bank ATM processes withdrawal requests. For security and mechanical reasons:
1. All withdrawals must be in **multiples of RM10**.
2. The customer must have a **sufficient account balance**.

**Task:**

Write functions that work together to validate these rules and return the new balance if successful, or an error message.

## Commit and Push Your Work

<Steps>

1. Run all the Lab 2 tests one last time.

2. Commit your work and push it to **GitHub**:

   ```console
   $ git add labs/lab02
   $ git commit -m "Complete Lab 2: Functions 2"
   $ git push
   ...
      a1b2c3d..e4f5a6b  main -> main
   ```

3. Refresh `github.com/GITHUB-USERNAME/CP125-Class-Repo` in the browser.

   You see the commit message **Complete Lab 2: Functions 2** on `labs/lab02`.

</Steps>

<!-- Removed from Lab 2 for now: Decomposition and the old Exercises 4, 5, 6, 8 and 10.

## Decomposition: Breaking Down Complex Problems

Decomposition is the art of breaking a large, complex task into smaller, manageable functions. Instead of writing one massive function that does everything, you create several small functions that each handle one piece of the puzzle.

### Why Decompose?

Consider calculating an employee's monthly salary:
1. Base salary
2. Add allowances (transport, meal)
3. Add overtime pay
4. Subtract EPF (11%)
5. Subtract SOCSO (2%)
6. Calculate net salary

Writing this as one long calculation is error-prone and hard to understand. Instead, decompose it into steps.

### Step-by-Step Decomposition

<Do>

Create separate functions for each calculation step. Copy this into `exercise.py` and run it:

</Do>

```python
def calculate_allowances():
    transport = 200.00
    meal = 150.00
    return transport + meal

def calculate_overtime(base_salary, overtime_hours):
    hourly_rate = base_salary / 160  # Assuming 160 working hours per month
    overtime_rate = hourly_rate * 1.5  # 1.5x for overtime
    return overtime_hours * overtime_rate

def calculate_epf(gross_salary):
    return gross_salary * 0.11

def calculate_socso(gross_salary):
    return gross_salary * 0.02

def calculate_net_salary(base_salary, overtime_hours):
    # Step 1: Calculate gross salary
    allowances = calculate_allowances()
    overtime = calculate_overtime(base_salary, overtime_hours)
    gross = base_salary + allowances + overtime

    # Step 2: Calculate deductions
    epf = calculate_epf(gross)
    socso = calculate_socso(gross)

    # Step 3: Calculate net
    net = gross - epf - socso
    return net

# Use it
salary = calculate_net_salary(5000, 10)
print(f"Net salary: RM{salary:.2f}")
```

```console
$ uv run python labs/lab02/exercise.py
Net salary: RM5062.31
```

Each function is simple and focused. If EPF rate changes, you only modify `calculate_epf()`. If overtime rules change, you only modify `calculate_overtime()`.

This approach makes debugging easier too. If the final number seems wrong, you can test each function individually to find which step has the bug.
## Exercise 4: Bouncing Ball Simulation <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise4/exercise4.py`.

</Do>

**Situation:**

A ball is dropped from a certain height. When it hits the ground, it bounces back up but only reaches 80% of its previous height due to energy loss. The ball continues bouncing, getting lower each time, until the bounce height becomes less than 1 unit. At that point, the ball is considered stopped.

Your task is to simulate this bouncing behavior.

**You need to calculate:**
1. How many times the ball bounces before stopping
2. The total distance traveled by the ball (including the initial drop and all bounces up and down)

**Rules:**
- Each bounce reaches 80% of the previous height
- Ball stops when bounce height is less than 1
- Total distance includes: initial drop + (each bounce up + down)

**Task:**

Write functions that work together to simulate the bouncing ball and return the bounce count and total distance.
## Exercise 5: Level Up Calculator <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise5/exercise5.py`.

</Do>

**Situation:**

In a game, leveling up requires XP. Each level requires more XP than the previous:

| Level up | XP needed |
|---|---|
| 1 → 2 | 100 |
| 2 → 3 | 200 |
| 3 → 4 | 300 |
| ... | +100 more each level |

A player has a total amount of XP. Calculate what level they reach and how much XP is left over.

**You need to find:**
1. The player's final level
2. The remaining XP after leveling

**Rules:**
- Start at level 1
- Each level costs 100 more XP than the previous
- Keep leveling up until not enough XP for next level

**Task:**

Write functions that work together to calculate the player's final level and remaining XP.
## Exercise 6: Drone Battery Manager <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise6/exercise6.py`.

</Do>

**Situation:**

A drone is performing a forest survey. It consumes **1.5% battery per 10 meters** traveled. If the drone is in **"Sport Mode"**, this battery consumption **increases by 50%**. The drone needs to know if it has enough power to complete its mission and safely fly back to its starting point.

**Task:**

Write functions that work together to estimate battery usage for a **round trip** and return if it is safe to fly.
## Exercise 8: RPG Strike Calculator <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise8/exercise8.py`.

</Do>

**Situation:**

A role-playing game calculates combat damage based on a hero's **Luck** and **Base Attack**. If the hero's Luck is **above 70**, they land a "Critical Hit" that **doubles** their attack power. The final damage dealt is the attack power minus the **Enemy's Defense**.

**Task:**

Write functions that work together to calculate the enemy's final health (Health - Damage) and return it.
## Exercise 10: Smart Garden Controller <Badge type="warning" text="Task" />

<Do>

Open `labs/lab02/exercise10/exercise10.py`.

</Do>

**Situation:**

A smart home system manages garden watering. It should turn on the pump ONLY if:
1. Soil moisture is **below 30%**.
2. It is a **safe time** to water. (It is dangerous to water between **10 AM and 4 PM** because the sun might scorch the leaves, UNLESS the temperature is **above 40°C**, in which case the plants need cooling anyway).

**Task:**

Write functions that work together to decide if the water pump should be triggered.

-->

<!-- Previous Lab 2 (Lists and Data Structures), hidden for now.

# Lab 02: Lists and Data Structures

## Pull and Update in VS Code

Before starting any lab, you need to make sure that the repo in your **GitHub** is the latest one. [Sync the repo](./pre-lab-01.md#syncing-your-fork) if the `upstream` repo have been updated.

Once the online repo is in-sync, bring those changes down to your PC. In **Git Bash**, inside `CP125-Class-Repo`:

<Action>

```bash
git pull
```

</Action>

<Check>

Either a list of new files and `Fast-forward`, or `Already up to date.`

</Check>

## Why Do We Need Data Structures?

Launch **VS Code** and open the `exercise.py` file in `/labs/lab02/`. We'll discover why storing multiple values in individual variables becomes a nightmare.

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

## Exercise 1: Pixel Brightness Checker <Badge type="warning" text="Task" />

Navigate to `/labs/lab02/exercise1/exercise1.py`.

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

Write a function that takes a list of pixel values, returns the count of bright spots.

## Exercise 2: Subway Station Hop Counter <Badge type="warning" text="Task" />

Navigate to `/labs/lab02/exercise2/exercise2.py`.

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

Write functions that:
1. Find a station's position in the list
2. Calculate the stops between two stations

## Exercise 3: Cinema Seat Finder <Badge type="warning" text="Task" />

Navigate to `/labs/lab02/exercise3/exercise3.py`.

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

Write a function that takes a list of seats, returns `True` if adjacent empty seats exist, `False` otherwise.

## Exercise 4: Weather Trend Analyzer <Badge type="warning" text="Task" />

Navigate to `/labs/lab02/exercise4/exercise4.py`.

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

Write a function that takes a list of temperatures, returns `True` if a warming trend exists, `False` otherwise.

## Exercise 5: Race Overtake Detector <Badge type="warning" text="Task" />

Navigate to `/labs/lab02/exercise5/exercise5.py`.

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

Write functions that:
1. Find a car's position in a checkpoint list
2. Determine if one car overtook another

## Commit and Push Your Work

After completing all exercises, save all your files and commit them to your repository.

Use **VS Code**'s source control panel to stage your changes, add a meaningful commit message like "Complete Lab 2: Lists and Data Structures", and push your changes to **GitHub**. Check your repository online to ensure all files have been uploaded successfully.

-->
