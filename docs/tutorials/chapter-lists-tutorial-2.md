---
title: Lists - Tutorial 2
outline: deep
---

# Lists - Tutorial 2

Read each question and write a function to solve it.

## Question 1: Cancelled Bookings <Badge type="tip" text="Question" />

A tuition centre keeps a list of student names booked for a class, and a student can be booked more than once. When a student cancels, **every** one of their bookings must be removed.

Write a function that takes the list of bookings and the list of students who cancelled, and returns the bookings that are left.

| Input | Output |
|---|---|
| `["Ali", "Sara", "Ali", "Abu"]`, `["Ali"]` | `["Sara", "Abu"]` |
| `["Ali", "Sara", "Abu"]`, `["Abu", "Sara"]` | `["Ali"]` |
| `["Ali"]`, `["Siti"]` | `["Ali"]` |
| `[]`, `["Ali"]` | `[]` |

## Question 2: Expired Stock <Badge type="tip" text="Question" />

A shop keeps a list of how many days each item on a shelf has left before it expires. Any item with `0` or fewer days left must be taken off the shelf.

Write a function that takes the list, removes the expired items from it **using `remove()`**, and returns the list.

| Input | Output |
|---|---|
| `[3, 0, -1, 5, 0]` | `[3, 5]` |
| `[2, 4]` | `[2, 4]` |
| `[0, 0]` | `[]` |
| `[]` | `[]` |

## Question 3: Middle House Price <Badge type="tip" text="Question" />

A property agent wants the middle price of the houses sold this month. Arrange the prices from lowest to highest and take the one in the middle. If there is an even number of prices, take the average of the two in the middle. If no houses were sold, return `0`.

| Input | Output |
|---|---|
| `[700, 400, 900]` | `700` |
| `[700, 400, 900, 600]` | `650.0` |
| `[550]` | `550` |
| `[]` | `0` |

## Question 4: Best Quizzes Count <Badge type="tip" text="Question" />

Only a student's **best** `n` quiz scores count towards their total. If there are fewer than `n` quizzes, all of them count.

Write a function that takes the list of quiz scores and `n`, and returns the total.

| Input | Output |
|---|---|
| `[6, 9, 7, 10]`, `3` | `26` |
| `[4, 4, 9]`, `2` | `13` |
| `[8, 5]`, `3` | `13` |
| `[]`, `2` | `0` |

## Question 5: Class Rank <Badge type="tip" text="Question" />

Given a list of marks and one mark, find the rank of that mark. The highest mark is rank 1. No two marks in the list are the same. If the mark is not in the list, return `-1`.

| Input | Output |
|---|---|
| `[70, 90, 80, 60]`, `90` | `1` |
| `[70, 90, 80, 60]`, `70` | `3` |
| `[70, 90, 80, 60]`, `60` | `4` |
| `[85]`, `85` | `1` |
| `[70, 90, 80, 60]`, `50` | `-1` |

## Question 6: Return Visit <Badge type="tip" text="Question" />

A clinic records patient names in the order they visit. For a given patient, how many visits apart are their **first** and **second** visits? If the patient did not come at least twice, return `-1`.

| Input | Output |
|---|---|
| `["Ali", "Sara", "Abu", "Ali"]`, `"Ali"` | `3` |
| `["Ali", "Ali", "Sara", "Ali"]`, `"Ali"` | `1` |
| `["Sara", "Ali"]`, `"Ali"` | `-1` |
| `[]`, `"Ali"` | `-1` |

## Question 7: Clinic Queue <Badge type="tip" text="Question" />

A clinic has a priority queue and a normal queue. Everyone in the priority queue goes before everyone in the normal queue. Some patients have already been served and must be taken out of the queues.

Write a function that takes the priority queue, the normal queue, the list of patients already served and a patient's name, and returns that patient's place in the line, starting from 1. If the patient is not waiting, return `-1`.

| Input | Output |
|---|---|
| `["Mei"]`, `["Ali", "Sara", "Abu"]`, `["Ali"]`, `"Abu"` | `3` |
| `["Mei"]`, `["Ali", "Sara"]`, `[]`, `"Ali"` | `2` |
| `["Mei", "Siti"]`, `["Ali"]`, `["Mei", "Siti"]`, `"Ali"` | `1` |
| `["Mei"]`, `["Ali"]`, `["Ali"]`, `"Ali"` | `-1` |
