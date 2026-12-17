---
title: Lists - Tutorial 2 Answers
outline: deep
---

# Lists - Tutorial 2 - Answers

## Question 1: Cancelled Bookings

```python
def remove_cancelled(bookings, cancelled):
    result = bookings.copy()
    for item in cancelled:
        while item in result:
            result.remove(item)
    return result
```

## Question 2: Expired Stock

```python
def clear_expired(shelf):
    shelf_copy = shelf.copy()
    for item in shelf_copy:
        if item <= 0:
            shelf.remove(item)
    return shelf
```

## Question 3: Middle House Price

```python
def find_middle_price(prices):
    if len(prices) == 0:
        return 0
    prices.sort()
    middle = len(prices) // 2
    if len(prices) % 2 == 1:
        return prices[middle]
    return (prices[middle - 1] + prices[middle]) / 2
```

## Question 4: Best Quizzes Count

```python
def calculate_best_total(scores, n):
    ordered = scores.copy()
    ordered.sort(reverse=True)
    total = 0
    count = 0
    for item in ordered:
        if count < n:
            total = total + item
            count = count + 1
    return total
```

## Question 5: Class Rank

```python
def find_rank(marks, mark):
    if mark not in marks:
        return -1
    marks.sort(reverse=True)
    return marks.index(mark) + 1
```

## Question 6: Return Visit

```python
def find_return_gap(visits, name):
    if name not in visits:
        return -1
    first = visits.index(name)
    for i in range(first + 1, len(visits)):
        if visits[i] == name:
            return i - first
    return -1
```

## Question 7: Clinic Queue

```python
def find_queue_position(priority, normal, served, name):
    queue = priority + normal
    for item in served:
        while item in queue:
            queue.remove(item)
    if name not in queue:
        return -1
    return queue.index(name) + 1
```
