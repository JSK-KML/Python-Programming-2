---
outline: deep
title: Lab 1 - Functions
---

# Lab 01: Functions

A <Term def="A named block of code that does one job. You write it once, then run it as many times as you like by calling its name.">function</Term> lets you write a piece of code once and use it again and again. In this lab you turn repeated code into a function, decide what goes in as parameters, learn the parts of a function, and see why `return` is not the same as `print`. Then you write six functions of your own and check them with **pytest**.

Everything runs in the **VS Code** terminal (Git Bash), inside `CP125-Class-Repo`, as you set it up in the [Pre-Lab](./pre-lab-01.md).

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

## Create Your Practice File

<Steps>

1. In the `Explorer`, right-click `labs/lab01`, choose `New File...` and name it `exercise.py`.

2. Check that it runs:

   ```console
   $ uv run python labs/lab01/exercise.py
   ```

   Nothing is printed yet, and there is no error.

</Steps>

::: tip Run it
Every time this lab says **run it**, save the file with `Ctrl` + `S` and run `uv run python labs/lab01/exercise.py` in the terminal.
:::

## Spot the Repetition

A food stall works out every bill the same way: the meal price, plus 6% SST, plus a RM2.00 service charge.

<Do>

Copy this into `exercise.py` and run it:

</Do>

```python
# Customer 1 - Nasi Lemak
price1 = 8.50
tax1 = price1 * 0.06  # 6% SST
service1 = 2.00
total1 = price1 + tax1 + service1
print(f"Customer 1 total: RM{total1:.2f}")

# Customer 2 - Roti Canai
price2 = 3.50
tax2 = price2 * 0.06  # 6% SST
service2 = 2.00
total2 = price2 + tax2 + service2
print(f"Customer 2 total: RM{total2:.2f}")

# Customer 3 - Mee Goreng
price3 = 7.00
tax3 = price3 * 0.06  # 6% SST
service3 = 2.00
total3 = price3 + tax3 + service3
print(f"Customer 3 total: RM{total3:.2f}")
```

```console
$ uv run python labs/lab01/exercise.py
Customer 1 total: RM11.01
Customer 2 total: RM5.71
Customer 3 total: RM9.42
```

The answers are right, but the same four lines appear three times. Only the price is different.

::: warning Problem
If SST goes up to 8%, you must change `0.06` in three places. With 100 customers it is 100 places, and missing one gives a customer the wrong bill.
:::

## Write Your First Function

<Do>

Replace everything in `exercise.py` with this and run it:

</Do>

```python
def calculate_bill(meal_price):
    tax = meal_price * 0.06  # 6% SST
    service_charge = 2.00
    total = meal_price + tax + service_charge
    return total

total1 = calculate_bill(8.50)  # Nasi Lemak
print(f"Customer 1 total: RM{total1:.2f}")

total2 = calculate_bill(3.50)  # Roti Canai
print(f"Customer 2 total: RM{total2:.2f}")

total3 = calculate_bill(7.00)  # Mee Goreng
print(f"Customer 3 total: RM{total3:.2f}")
```

```console
$ uv run python labs/lab01/exercise.py
Customer 1 total: RM11.01
Customer 2 total: RM5.71
Customer 3 total: RM9.42
```

Same output, but the bill is now worked out in **one** place. Compare what it takes to change SST to 8% (the highlighted lines):

<Tabs label="Changing SST to 8%">
<Tab label="Without a function">

Three edits, one per customer:

```python{3,10,17}
# Customer 1 - Nasi Lemak
price1 = 8.50
tax1 = price1 * 0.08
service1 = 2.00
total1 = price1 + tax1 + service1
print(f"Customer 1 total: RM{total1:.2f}")

# Customer 2 - Roti Canai
price2 = 3.50
tax2 = price2 * 0.08
service2 = 2.00
total2 = price2 + tax2 + service2
print(f"Customer 2 total: RM{total2:.2f}")

# Customer 3 - Mee Goreng
price3 = 7.00
tax3 = price3 * 0.08
service3 = 2.00
total3 = price3 + tax3 + service3
print(f"Customer 3 total: RM{total3:.2f}")
```

</Tab>
<Tab label="With a function">

One edit, however many customers there are:

```python{2}
def calculate_bill(meal_price):
    tax = meal_price * 0.08
    service_charge = 2.00
    total = meal_price + tax + service_charge
    return total
```

</Tab>
</Tabs>

### Watch It Run in the Debugger

Reading code tells you what *should* happen. The <Term def="A VS Code tool that pauses your program on a line you choose, then runs it one line at a time while showing the value of every variable.">debugger</Term> shows you what *does* happen, one line at a time. Use it to watch **Python** jump into `calculate_bill`, fill in `meal_price`, and carry `11.01` back out.

Your `exercise.py` should still hold the function from above. These are its line numbers:

```python:line-numbers {7}
def calculate_bill(meal_price):
    tax = meal_price * 0.06  # 6% SST
    service_charge = 2.00
    total = meal_price + tax + service_charge
    return total

total1 = calculate_bill(8.50)  # Nasi Lemak
print(f"Customer 1 total: RM{total1:.2f}")
```

<Steps>

1. Move your mouse just left of line number **7**. A faint red dot appears. Click it to set a <Term def="A marker on a line where the debugger pauses the program before that line runs.">breakpoint</Term>: the dot stays red.

   <p align="center">
       <img src="/labs/lab-01/debug-step1.png" alt="A red breakpoint dot next to line 7" width="450"/>
   </p>

2. Click the **Run and Debug** icon (the play button with a bug) in the left bar, then click `Show automatic Python configurations`.

   <p align="center">
       <img src="/labs/lab-04/lab-4-2.png" alt="Run and Debug panel" width="300"/>
   </p>

3. Choose the first `Python Debugger: Python File`, the one marked `cp125-class-repo`.

   <p align="center">
       <img src="/labs/lab-04/lab-4-3.png" alt="Select Launch Configuration" width="400"/>
   </p>

4. The debugger starts by itself. If it doesn't, click the green play button at the top of **Run and Debug**. Use this button whenever you want to start the debugger again.

   <p align="center">
       <img src="/labs/lab-01/debug-step4.png" alt="Green play button at the top of Run and Debug" width="320"/>
   </p>

5. The program stops at your breakpoint. Line 7 is **yellow**, and a toolbar floats at the top of the editor.

   <p align="center">
       <img src="/labs/lab-01/debug-step5.png" alt="Paused on line 7, with the debug toolbar at the top" width="500"/>
   </p>

   The yellow line is the line that runs **next**. It has not run yet.

6. Look at `Variables` on the left. `Locals` lists every variable that exists right now.

   <p align="center">
       <img src="/labs/lab-01/debug-step6.png" alt="Variables: special variables and function variables, no total1" width="320"/>
   </p>

   Your function is inside the folded `function variables` group. There is no `total1` yet, because line 7 has not run.

7. Click **Step Into**, the blue downward arrow in the toolbar (or press `F11`).

   <p align="center">
       <img src="/labs/lab-04/lab-4-6.png" alt="The debug toolbar; Step Into is the downward arrow" width="220"/>
   </p>

   The yellow line jumps **up** to line 2, inside `calculate_bill`. `Variables` now shows `meal_price = 8.5`, and **VS Code** also writes it at the end of line 2: the argument `8.50` went into the parameter.

   <p align="center">
       <img src="/labs/lab-01/debug-step7.png" alt="Paused on line 2; Variables shows meal_price = 8.5" width="640"/>
   </p>

8. Click **Step Into** three more times. Each click runs the yellow line and stops on the next one. Watch `Variables`:

   | After click | Yellow line | New in `Variables` |
   |---|---|---|
   | 1 | 3 | `tax = 0.51` |
   | 2 | 4 | `service_charge = 2.0` |
   | 3 | 5 `return total` | `total = 11.01` |

9. Keep clicking **Step Into** until the yellow line is back on line 8, outside the function. Look at `Variables`:

   <p align="center">
       <img src="/labs/lab-01/debug-step9.png" alt="Variables: (return) calculate_bill = 11.01 and total1 = 11.01" width="360"/>
   </p>

   - `meal_price`, `tax`, `service_charge` and `total` are gone: they only exist while the function runs.
   - `(return) calculate_bill = 11.01` is the value the function sent back.
   - `total1 = 11.01`: line 7 has finished, and the returned value is stored in `total1`.

10. Click the red square in the toolbar to stop the debugger.

</Steps>

#### Your Turn <Badge type="try" text="Try it" />

Add the second customer under line 8, put the breakpoint on it, and step into it again:

```python
total2 = calculate_bill(3.50)  # Roti Canai
```

Check that `Variables` shows `meal_price = 3.5` and `tax = 0.21`, and back outside, `total2 = 5.71`. Same body, different argument.

::: tip Keep using it
The debugger is the fastest way to find out why a function gives the wrong answer. Put a breakpoint on the call, step into the function, and check each variable against what you expected.
:::

::: warning Define it before you call it
Because **Python** reads from top to bottom, the `def` must come before the first call. Move the call above the `def` and you get `NameError: name 'calculate_bill' is not defined`.
:::

## Choose the Parameters

A <Term def="A variable in the function header that receives a value when the function is called, like meal_price.">parameter</Term> is the part of the function that can be different each time you call it. To find the parameters, put the repeated blocks side by side and compare them line by line:

| Line | Customer 1 | Customer 2 | Same every time? |
|---|---|---|---|
| Price | `8.50` | `3.50` | **No** → parameter |
| Tax | `price1 * 0.06` | `price2 * 0.06` | Yes → body |
| Service charge | `2.00` | `2.00` | Yes → body |
| Total | `price1 + tax1 + service1` | `price2 + tax2 + service2` | Yes → body |

Only the price changes, so `calculate_bill` has one parameter, `meal_price`. Everything that stays the same goes inside the function.

### Two Parameters

When more than one value changes, each one becomes a parameter. In these rectangles both the length and the width change:

<Tabs label="Rectangle areas">
<Tab label="Repeated code">

```python
# Rectangle 1
length1 = 5
width1 = 3
area1 = length1 * width1
print(f"Rectangle 1: {area1}")

# Rectangle 2
length2 = 10
width2 = 4
area2 = length2 * width2
print(f"Rectangle 2: {area2}")

# Rectangle 3
length3 = 7
width3 = 2
area3 = length3 * width3
print(f"Rectangle 3: {area3}")
```

</Tab>
<Tab label="With a function">

```python
def calculate_rectangle_area(length, width):
    area = length * width
    return area

print(f"Rectangle 1: {calculate_rectangle_area(5, 3)}")
print(f"Rectangle 2: {calculate_rectangle_area(10, 4)}")
print(f"Rectangle 3: {calculate_rectangle_area(7, 2)}")
```

</Tab>
</Tabs>

<Do>

Type the function version into `exercise.py` and run it:

</Do>

```console
$ uv run python labs/lab01/exercise.py
Rectangle 1: 15
Rectangle 2: 40
Rectangle 3: 14
```

::: tip Finding the parameters
1. Put the repeated blocks side by side.
2. Every value that changes becomes a parameter.
3. Everything that stays the same becomes the body.
:::

#### Your Turn <Badge type="try" text="Try it" />

This code prints two students' marks:

```python
# Student 1
name1 = "Ahmad"
marks1 = 85
print(f"{name1} scored {marks1} marks")

# Student 2
name2 = "Fatimah"
marks2 = 92
print(f"{name2} scored {marks2} marks")
```

<Do>

Write a function `display_score` that replaces the repeated lines, call it once for each student, and run it:

</Do>

```console
$ uv run python labs/lab01/exercise.py
Ahmad scored 85 marks
Fatimah scored 92 marks
```

Decide first: how many parameters does `display_score` need?

## The Parts of a Function

Every function has a **header** and a **body**, and it only runs when you **call** it.

<FunctionParts num="1.1" caption="The parts of calculate_bill and of the line that calls it. The argument and the parameter share a colour: 8.50 goes into meal_price." />

## Parameters and Arguments

A parameter is the empty box in the header. An <Term def="The actual value you pass to a function when you call it, like 8.50 in calculate_bill(8.50).">argument</Term> is the value you put in that box when you call the function. **Python** fills the boxes **in order**: the first argument goes into the first parameter, the second into the second, and so on.

<Figure src="/labs/lab-01/args-to-params.svg" num="1.2" caption="Arguments go into parameters by position: 70 goes into weight, 1.75 goes into height." />

<Do>

Replace the code in `exercise.py` with this and run it:

</Do>

```python
def calculate_bmi(weight, height):
    bmi = weight / (height * height)
    return bmi

result = calculate_bmi(70, 1.75)
print(f"BMI: {result:.2f}")
```

```console
$ uv run python labs/lab01/exercise.py
BMI: 22.86
```

### Order and Number Matter

The arguments must match the parameters in **number** and in **order**. See what happens to this function when they don't:

```python
def calculate_total(price, quantity, discount):
    subtotal = price * quantity
    total = subtotal - discount
    return total
```

<Tabs label="Calling calculate_total">
<Tab label="Correct">

```python
print(calculate_total(50, 3, 10))  # price=50, quantity=3, discount=10
```

```console
$ uv run python labs/lab01/exercise.py
140
```

Three arguments in the right order: 50 × 3 − 10 = 140.

</Tab>
<Tab label="Wrong order">

```python
print(calculate_total(10, 3, 50))  # price=10, quantity=3, discount=50
```

```console
$ uv run python labs/lab01/exercise.py
-20
```

No error, but the answer is wrong: **Python** put `10` into `price` and `50` into `discount`. This is the dangerous one, because nothing warns you.

</Tab>
<Tab label="Missing argument">

```python
print(calculate_total(50, 3))
```

```console
$ uv run python labs/lab01/exercise.py
Traceback (most recent call last):
  ...
TypeError: calculate_total() missing 1 required positional argument: 'discount'
```

Two arguments for three parameters, so **Python** stops with a `TypeError`.

</Tab>
</Tabs>

## Return vs Print

`print` and `return` both seem to "give you the answer", but they do different jobs:

| | `print(value)` | `return value` |
|---|---|---|
| Shows the value on the screen | Yes | No |
| Gives the value back to the caller | No | Yes |
| Can you store or calculate with it? | No | Yes |

<Steps>

1. Replace the code in `exercise.py` with this and run it:

   ```python
   def add_with_print(a, b):
       result = a + b
       print(result)  # shows the number

   def add_with_return(a, b):
       result = a + b
       return result  # gives the number back

   x = add_with_print(5, 3)
   print(f"x contains: {x}")

   y = add_with_return(5, 3)
   print(f"y contains: {y}")
   ```

   ```console
   $ uv run python labs/lab01/exercise.py
   8
   x contains: None
   y contains: 8
   ```

   `add_with_print` showed `8` on the screen but gave nothing back, so `x` is <Term def="Python's value for 'nothing'. A function without a return statement gives back None.">None</Term>. A function with no `return` always gives back `None`.

2. Now try to use `x` and `y` in a calculation. Add these two lines at the bottom and run it again:

   ```python
   print(y + 1)
   print(x + 1)
   ```

   ```console
   $ uv run python labs/lab01/exercise.py
   8
   x contains: None
   y contains: 8
   9
   Traceback (most recent call last):
     ...
   TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'
   ```

   `y + 1` works because `y` holds `8`. `x + 1` fails because `x` holds `None`, and you can't add 1 to nothing.

</Steps>

::: tip When to use each
Use `return` when the result is needed by the rest of your program: to store it, compare it or calculate with it. Use `print` only to show something to the user.
:::

## Test Your Exercises

Each exercise file starts empty: write the whole function yourself, `def` line included, with the exact name and parameters the exercise gives. Run the **pytest** tests for each exercise before you move on to the next one.

## Exercise 1: Road Trip Budgeter <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise1/exercise1.py`.

</Do>

**Situation:**

A driver wants to know if their money is enough for the fuel on a **round trip**: to the destination and back again. Their car always travels **10 km on 1 litre** of fuel, and fuel always costs **RM2.00 a litre**.

**Task:**

Write a function `is_budget_sufficient` that returns `True` if the fuel for the whole round trip costs **no more than** the budget, and `False` otherwise.

| Parameter | Meaning |
|---|---|
| `one_way_km` | Distance to the destination, in km |
| `budget` | Money the driver has, in RM |

**Example:**

| Input | Output |
|---|---|
| `100, 40` | `True` |
| `100, 39` | `False` |

## Exercise 2: Camping Logistics <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise2/exercise2.py`.

</Do>

**Situation:**

A camp organiser needs to know how much the tents will cost. Every tent holds the same number of people, and you can't rent part of a tent: 13 people with 4 per tent need **4** tents, not 3.25.

**Task:**

Write a function `calculate_tent_cost` that returns the total cost of the tents.

| Parameter | Meaning |
|---|---|
| `participants` | Number of people at the camp |
| `tent_capacity` | Number of people one tent holds |
| `tent_price` | Price of one tent, in RM |

**Example:**

| Input | Output |
|---|---|
| `12, 4, 100` | `300` |
| `13, 4, 100` | `400` |

::: tip Rounding up
`math.ceil` rounds a number **up**: `math.ceil(3.25)` is `4`. Add `import math` at the top of your file to use it.
:::

## Exercise 3: Secure Vault System <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise3/exercise3.py`.

</Do>

**Situation:**

A vault only opens for two people, each with their own PIN:

| Name | PIN |
|---|---|
| `"Director"` | `1122` |
| `"Security"` | `9900` |

Any other name, any other PIN, or a correct PIN with the wrong name must be refused.

**Task:**

Write a function `validate_entry(name, pin)` that returns `True` if the entry is allowed and `False` otherwise. `name` is a string and must match exactly, capital letters included. `pin` is a whole number.

**Example:**

| Input | Output |
|---|---|
| `"Director", 1122` | `True` |
| `"Director", 9900` | `False` |
| `"director", 1122` | `False` |

## Exercise 4: Dynamic Parking Rate <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise4/exercise4.py`.

</Do>

**Situation:**

A car park charges for every hour a car stays. How much **one hour** costs depends on the type of car and the time of day:

| Car | Price for one hour |
|---|---|
| `"Electric"` | RM2.00, day or night |
| `"Hybrid"` | RM2.00 at night, RM5.00 during the day |
| Any other car | RM5.00, day or night |

Night is from 10pm to 6am: the hours `22`, `23`, `0`, `1`, `2`, `3`, `4`, `5` and `6`.

**Task:**

Write a function `get_hourly_rate(vehicle_type, hour)` that returns the price for **one hour** of parking. `hour` is the hour of the day on a 24-hour clock, from `0` to `23` (so `13` is 1pm).

**Example:**

| Input | Output |
|---|---|
| `"Hybrid", 23` | `2.0` |
| `"Hybrid", 13` | `5.0` |
| `"Sedan", 2` | `5.0` |

## Exercise 5: Triangle Checker <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise5/exercise5.py`.

</Do>

**Situation:**

A geometry app needs to know if three lengths can form a triangle. They can only if **every** pair of sides adds up to more than the third side:

1. `a + b > c`
2. `a + c > b`
3. `b + c > a`

**Task:**

Write a function `is_valid_triangle(a, b, c)` that returns `True` if the three lengths can form a triangle, and `False` otherwise.

**Example:**

| Input | Output |
|---|---|
| `3, 4, 5` | `True` |
| `1, 2, 3` | `False` |

## Exercise 6: Leap Year Detector <Badge type="warning" text="Task" />

<Do>

Open `labs/lab01/exercise6/exercise6.py`.

</Do>

**Situation:**

A calendar app has to know which years have a 29 February. A year is a leap year if:

1. it divides exactly by 4,
2. **but not** if it also divides exactly by 100,
3. **unless** it also divides exactly by 400.

| Year | Leap year? | Why |
|---|---|---|
| 2024 | Yes | Divides by 4 |
| 1900 | No | Divides by 100 |
| 2000 | Yes | Divides by 400 |

**Task:**

Write a function `is_leap_year(year)` that returns `True` for a leap year and `False` otherwise.

**Example:**

| Input | Output |
|---|---|
| `2024` | `True` |
| `1900` | `False` |

## Commit and Push Your Work

<Steps>

1. Run all the Lab 1 tests one last time.

2. Commit your work and push it to **GitHub**:

   ```console
   $ git add labs/lab01
   $ git commit -m "Complete Lab 1: Functions"
   $ git push
   ...
      a1b2c3d..e4f5a6b  main -> main
   ```

3. Refresh `github.com/GITHUB-USERNAME/CP125-Class-Repo` in the browser.

   You see the commit message **Complete Lab 1: Functions** on `labs/lab01`.

</Steps>
