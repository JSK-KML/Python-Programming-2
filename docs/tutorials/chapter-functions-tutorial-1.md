---
title: Functions - Tutorial 1
outline: deep
---

# Functions - Tutorial 1

## **Exercise 1: Loops and Selection** <Badge type="tip" text="Question" />

**Read each scenario carefully. Write a program to solve each problem. Do not use functions yet.**

---

### **Scenario 1: Top Two Scores**

A judge scores **7 contestants**. Using a `for` loop, ask for each score, and keep track of the **highest** and the **second highest** score. After the loop, print both.

**Example Input:**
```
6
8
4
9
7
3
8
```

**Example Output:**
```
Highest: 9
Second highest: 8
```
*(Explanation: When 9 comes in, it becomes the highest and the old highest, 8, moves down to second. The last 8 is not higher than the second highest, so nothing changes.)*

---

### **Scenario 2: Peak Readings**

A sensor takes **8 readings**. A reading is a **peak** when it is higher than both the reading just before it and the reading just after it. Using a `for` loop, ask for each reading, and count how many peaks there are. After the loop, print that count. The first and last readings can never be peaks.

**Example Input:**
```
3
7
4
9
8
8
5
6
```

**Example Output:**
```
Peaks: 2
```
*(Explanation: 7 is a peak (3 < 7 > 4) and 9 is a peak (4 < 9 > 8). The two 8s are not peaks because neither is higher than the other.)*

---

### **Scenario 3: Lift Trips**

A lift starts on floor `0`. Write a program that keeps asking for the **next floor** the lift goes to, until the user enters `-1`. Add up the total number of floors the lift travels, counting both up and down, and count how many times it **changes direction**. After the loop, print both. Going to the floor it is already on does not move the lift and does not change its direction.

**Example Input:**
```
5
2
8
8
3
-1
```

**Example Output:**
```
Floors travelled: 19
Direction changes: 3
```
*(Explanation: 0→5 up 5, 5→2 down 3 (change 1), 2→8 up 6 (change 2), 8→8 no move, 8→3 down 5 (change 3). Total = 5 + 3 + 6 + 5 = 19.)*

---

## **Exercise 2: Scenario-Based Problems** <Badge type="tip" text="Question" />

**Read each scenario carefully and answer the questions:**

---

### **Scenario 1: Library Fine System**

A library system calculates fines for overdue books. The rules are:
- First 3 days overdue: RM1.00 per day
- More than 3 days overdue: RM2.00 per day
- Maximum fine per book: RM50.00
- Reference books have double fines

Call the fuction using these details:

Ahmad borrows a reference book and returns it 10 days late.



---

### **Scenario 2: Student Scholarship Calculator**

A university offers scholarships based on these criteria:
- CGPA 3.8-4.0: Full scholarship (100% tuition waiver)
- CGPA 3.5-3.79: Partial scholarship (50% waiver)
- CGPA 3.0-3.49: Merit award (25% waiver)
- CGPA below 3.0: No scholarship



Call the fuction using these details:

Aishah has CGPA 3.6 and tuition fee RM10,000.


---

### **Scenario 3: Employee Payroll System**

Company payroll rules:
- Basic salary = Hours worked × Hourly rate

- EPF deduction: 11% of (Basic salary)


Call the function using these details:

Employee Ali works 45 hours at RM25/hour



---

### **Scenario 4: E-commerce Shipping Calculator**

Online shop shipping rules:
- Weight-based charges:
  - 0-1kg: RM5
  - 1-5kg: RM8
  - 5-10kg: RM12
  - Above 10kg: RM12 + (RM2 per extra kg)
- Free shipping if order value ≥ RM150


Call the function using these details:

Customer orders 7.5kg item worth RM180


---

### **Scenario 5: Restaurant Bill Calculator**

A restaurant calculates bills with these rules:
- Food total + Service charge (10% of food total)
- Government tax: 6% of (Food total + Service charge)
- Final bill = Food total + Service charge + Tax
- If bill ≥ RM200, apply 5% discount to food total before calculating service charge and tax

Call the function using these details:

Customer orders RM250 worth of food

---

### **Scenario 6: Parking Fee System**

A parking lot charges:
- First hour: RM3
- Each additional hour: RM2
- Maximum charge per day: RM20
- Lost ticket: Flat rate RM50

Call the function using these details:

Car parks for 8 hours with valid ticket

---

### **Scenario 7: Movie Ticket Pricing**

Cinema ticket pricing:
- Child (< 12 years): RM8
- Student (12-17 years): RM12
- Adult (18-59 years): RM18
- Senior (≥ 60 years): RM10
- Weekend surcharge: +RM3 per ticket
- 3D movie: +RM5 per ticket

Call the function using these details:

23-year-old adult, weekend, 3D movie

---

### **Scenario 8: Electricity Bill Calculator**

Electricity tariff rates:
- First 200 units: RM0.218 per unit
- Next 100 units (201-300): RM0.334 per unit
- Next 300 units (301-600): RM0.516 per unit
- Above 600 units: RM0.546 per unit
- Service charge: RM3.00 (flat)

Call the function using these details:

Household uses 450 units in a month

---

### **Scenario 9: Car Insurance Premium**

Insurance calculation based on:
- Base premium: RM1000
- Age factor:
  - Under 25: +30%
  - 25-60: No change
  - Above 60: +20%
- Accident history:
  - No claims: -10%
  - 1 claim: No change
  - 2+ claims: +25%

Call the function using these details:

28-year-old driver with 1 previous claim

---

### **Scenario 10: Water Bill System**

Water billing structure:
- First 35m³: RM0.57 per m³
- Next 15m³ (36-50m³): RM1.03 per m³
- Above 50m³: RM1.50 per m³
- Meter rental: RM1.50 (flat)
- Service charge: RM0.50 (flat)

Call the function using these details:

Household uses 68m³ of water

---

### **Scenario 11: Student Report Card Generator**

A teacher needs to process exam results and generate a report card.

**Requirements:**
1. Calculate average of 3 subject scores
2. Determine grade: A (≥80), B (≥60), C (<60)
3. Generate formatted report card with student name, scores, average, and grade

**Test with these details:**

Student "Ahmad", Scores: Math 75, Science 82, English 68

---

### **Scenario 12: Product Inventory Manager**

Manage product stock levels and pricing.

**Requirements:**
1. Calculate discounted price: If quantity > 10, apply 15% discount. If quantity > 50, apply 25% discount
2. Check stock availability: Return True if requested quantity ≤ available stock, False otherwise
3. Calculate order total: Price × quantity (after discount), but only if stock is available (return 0 if not available)

**Test with these details:**

Price RM80, Quantity 45, Available stock 60

---

### **Scenario 13: Car Ownership Calculator**

Calculate the following for a car owner:

1. Monthly insurance premium:
   - Base premium: RM200/month
   - Age factor: Under 25 years old pays extra RM50/month
   - Accident-free discount: If no accidents in past 3 years, get 10% off total premium

2. Fuel cost for a trip:
   - Car uses 8 liters per 100km
   - Current fuel price: RM2.05 per liter

**Test with these details:**

Driver age: 23, No accidents in past 3 years, Trip distance: 150km

---

### **Scenario 14: Road Trip Planner**

You are planning a road trip from Ipoh to Kuala Lumpur. Your friend asks you two questions:

1. "How long will the trip take?" - Calculate travel time based on distance and average speed.

2. "How much is the toll?" - Toll rate is RM0.15 per km.

**Test with these details:**

Distance: 350km, Average speed: 90km/h

---

## **Exercise 3: Code Improvement** <Badge type="tip" text="Question" />

**The following code snippets function correctly, but they are written poorly. Your task is to IMPROVE them.**

---

### **Code A**

```python
# Calculating areas
radius_value = 5
pi_value = 3.14159
answer = pi_value * radius_value * radius_value
print(f"Area 1: {answer}")

radius_value_2 = 10
pi_value_2 = 3.14159
answer_2 = pi_value_2 * radius_value_2 * radius_value_2
print(f"Area 2: {answer_2}")

radius_value_3 = 7
pi_value_3 = 3.14159
answer_3 = pi_value_3 * radius_value_3 * radius_value_3
print(f"Area 3: {answer_3}")
```

---

### **Code B**

```python
student_score = 85

if student_score >= 90:
    print("Grade: A")

if student_score >= 80:
    if student_score < 90:
        print("Grade: B")

if student_score >= 70:
    if student_score < 80:
        print("Grade: C")

if student_score < 70:
    print("Grade: F")
```

---

### **Code C**

```python
item_price_1 = 50
quantity_1 = 3
total_cost_1 = item_price_1 * quantity_1
if total_cost_1 > 100:
    total_cost_1 = total_cost_1 * 0.9  # 10% discount
print(f"Item 1 Cost: {total_cost_1}")

item_price_2 = 120
quantity_2 = 1
total_cost_2 = item_price_2 * quantity_2
if total_cost_2 > 100:
    total_cost_2 = total_cost_2 * 0.9  # 10% discount
print(f"Item 2 Cost: {total_cost_2}")

grand_total_cost = total_cost_1 + total_cost_2
print(f"Grand Total: {grand_total_cost}")
```

---

### **Code D**

```python
# Conversion
fahrenheit_temp = 100
celsius_temp = (fahrenheit_temp - 32) * 5/9
print(f"Temp 1: {celsius_temp:.2f}")

fahrenheit_temp_2 = 212
celsius_temp_2 = (fahrenheit_temp_2 - 32) * 5/9
print(f"Temp 2: {celsius_temp_2:.2f}")

fahrenheit_temp_3 = 32
celsius_temp_3 = (fahrenheit_temp_3 - 32) * 5/9
print(f"Temp 3: {celsius_temp_3:.2f}")
```

---

### **Code E**

```python
# Interest calculation
money_invested = 1000
yearly_rate = 0.05
years_waited = 3
total_profit = money_invested * yearly_rate * years_waited
print(f"Profit 1: {total_profit}")

money_invested_2 = 5000
yearly_rate_2 = 0.04
years_waited_2 = 5
total_profit_2 = money_invested_2 * yearly_rate_2 * years_waited_2
print(f"Profit 2: {total_profit_2}")
```

---

### **Code F**

```python
# Paint calculator
wall_height = 10
wall_width = 12
wall_area = wall_height * wall_width
paint_needed = wall_area / 350
cost = paint_needed * 45
print(f"Wall 1: Area={wall_area}, Paint={paint_needed:.2f} gallons, Cost=RM{cost:.2f}")

wall_height_2 = 8
wall_width_2 = 15
wall_area_2 = wall_height_2 * wall_width_2
paint_needed_2 = wall_area_2 / 350
cost_2 = paint_needed_2 * 45
print(f"Wall 2: Area={wall_area_2}, Paint={paint_needed_2:.2f} gallons, Cost=RM{cost_2:.2f}")
```

---

### **Code G**

```python
# Employee Slip Generator
emp_name = "Ali"
base_pay = 2000
overtime_hours = 10
ot_rate = 15

ot_pay = overtime_hours * ot_rate
gross_pay = base_pay + ot_pay
tax = gross_pay * 0.11
net_pay = gross_pay - tax

print("--- PAYSLIP ---")
print(f"Name: {emp_name}")
print(f"Base: RM{base_pay}")
print(f"Overtime: RM{ot_pay}")
print(f"Tax: RM{tax}")
print(f"Net Pay: RM{net_pay}")
print("----------------")
```

---

### **Code H**

```python
# Process 5 student scores
total = 0
highest = 0
pass_count = 0

for i in range(5):
    score = int(input(f"Enter score {i+1}: "))
    total = total + score

    if score > highest:
        highest = score

    if score >= 50:
        pass_count = pass_count + 1

average = total / 5
pass_rate = (pass_count / 5) * 100

print(f"Average: {average}")
print(f"Highest: {highest}")
print(f"Pass rate: {pass_rate}%")
```

---

### **Code I**

```python
# Process daily sales for 7 days
total_sales = 0
best_day = 0
best_amount = 0
low_days = 0

for day in range(1, 8):
    sales = float(input(f"Day {day} sales: RM"))
    total_sales = total_sales + sales

    if sales > best_amount:
        best_amount = sales
        best_day = day

    if sales < 100:
        low_days = low_days + 1

average = total_sales / 7

print(f"Total: RM{total_sales}")
print(f"Average: RM{average}")
print(f"Best day: Day {best_day} (RM{best_amount})")
print(f"Days below target: {low_days}")
```


---

## **Exercise 4: Multiple Functions** <Badge type="tip" text="Question" />

**Each scenario needs more than one function. Some functions must call other functions, so the same work is written only once.**

---

### **Scenario 1: Dean's List**

A college works out each student's GPA from 4 subjects. Every mark is first turned into a grade point:

| Mark | Grade point |
|---|---|
| 80 and above | 4.0 |
| 65 – 79 | 3.0 |
| 50 – 64 | 2.0 |
| Below 50 | 0.0 |

The GPA is the average of the 4 grade points.

A student is on the **Dean's List** only if:
- the GPA is **3.5 or more**, and
- **no** subject has a grade point below **3.0**.

Write three functions:

1. `get_grade_point`: returns the grade point for one mark.
2. `calculate_gpa`: takes the 4 marks and returns the GPA.
3. `is_deans_list`: takes the 4 marks and returns `True` if the student is on the Dean's List, `False` otherwise.

**Test with:**
- `get_grade_point(85)` → `4.0`
- `get_grade_point(55)` → `2.0`
- `calculate_gpa(85, 90, 72, 80)` → `3.75`
- `calculate_gpa(65, 55, 45, 30)` → `1.25`
- `is_deans_list(85, 90, 72, 80)` → `True`
- `is_deans_list(95, 95, 95, 55)` → `False`
- `is_deans_list(80, 70, 68, 66)` → `False`

---

### **Scenario 2: Leap Year Calendar**

A leap year has 366 days instead of 365. To decide if a year is a leap year, check these rules in order:

1. If the year divides exactly by **400**, it **is** a leap year.
2. Otherwise, if it divides exactly by **100**, it is **not** a leap year.
3. Otherwise, if it divides exactly by **4**, it **is** a leap year.
4. Otherwise, it is **not** a leap year.

| Year | Leap year? | Why |
|---|---|---|
| 2000 | Yes | Divides by 400 |
| 1900 | No | Divides by 100, but not by 400 |
| 2024 | Yes | Divides by 4, but not by 100 |
| 2023 | No | Does not divide by 4 |

Write three functions:

1. `is_leap_year`: returns `True` if a year is a leap year, `False` otherwise.
2. `count_leap_years`: returns how many leap years there are from a start year to an end year, including both.
3. `next_leap_year`: returns the first leap year **after** a given year.

Both `count_leap_years` and `next_leap_year` must use `is_leap_year`.

**Test with:**
- `count_leap_years(2000, 2030)` → `8`
- `count_leap_years(1890, 1910)` → `4`
- `count_leap_years(2021, 2023)` → `0`
- `next_leap_year(2026)` → `2028`
- `next_leap_year(2024)` → `2028`
- `next_leap_year(1896)` → `1904`

---

### **Scenario 3: Mark Entry**

A lecturer types in the marks for Maths, Physics and Chemistry. A mark must be from 0 to 100. If it is not, the program shows `Invalid, enter 0 to 100` and asks again, **until a valid mark is entered**.

Write two functions:

1. `read_mark`: asks for one subject's mark, keeps asking until it is valid, and returns the mark.
2. `calculate_average`: reads the 3 marks using `read_mark` and returns their average.

**Test with** typing `80`, `150`, `70`, `-5`, `90`:

```
Maths mark: 80
Physics mark: 150
Invalid, enter 0 to 100
Physics mark: 70
Chemistry mark: -5
Invalid, enter 0 to 100
Chemistry mark: 90
80.0
```
