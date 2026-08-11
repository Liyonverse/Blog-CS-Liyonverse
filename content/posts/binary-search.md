---
title: "Binary search"
date: 2026-08-11
author: Liyonverse
tags: [Algorithms, Computer Science]
cover: "algo.jpg"
---

# What is this algorithm?


<!--more-->

# Binary search

---

> **Difficulty:** Intermediate 

> **Estimated Reading Time:** 10 minutes



Binary Search is significantly faster than Linear Search because it eliminates half of the remaining items with every single comparison.

How It Works...

Imagine searching for someone's name in a thick, printed phonebook:

- Open to the middle: Start directly at the center page.

- Check for the name: If you find it on that page, you’re done!

- Decide the direction: If it isn't there, check whether the name comes before or after that middle page alphabetically.

- Discard half:

 - If it comes before, ignore the entire second half of the phonebook.

 - If it comes after, ignore the entire first half.

- Repeat: Go to the middle of the remaining section and repeat the process until you find the name.

This simple strategy—cutting the search area in half each time—is the core concept behind Binary Search.

---

# A Real-Life Example: Finding Your Locker

Imagine a row of 7 lockers (numbered 1 through 7), each tagged with a name in alphabetical order. You want to find the locker with your name on it.

- Here is how Binary Search steps through it:

- Go to the middle locker (Locker 4):

- Look at the tag. If it has your name, congratulations! Your search is finished.

- Check the alphabetical position

- If your name comes before the tag on Locker 4, you can safely ignore Locker 4 and everything after it (Lockers 4, 5, 6, and 7).

- Move to the new middle locker (Locker 2)

- Check the tag. If it’s yours, you’re done!

- If it isn't, compare alphabetically again to check Locker 1 or Locker 3.

Instead of checking all 7 lockers one by one, Binary Search lets you find the right locker in just a few quick steps.

---

# Why do we need it?

You might wonder why we need Binary search. Here is why it is so useful:

- Searches faster than Linear Search.

- Cuts the search area in half after every comparison.

- Works very well with large amounts of sorted data.

- Commonly used when we need to find data efficiently.

Pro Tip for Beginners: Before jumping straight into Binary Search, I highly suggest coding a Linear Search first. It helps build your problem-solving confidence!

---

# Real-World Applications

Where is this algorithm used?

- Dictionary apps — quickly find a word in a sorted list.

- E-commerce — search through products sorted by price, rating, or other values.

- Library systems — find books in a collection sorted by title or ID.

- Databases — efficiently locate records when data is properly indexed.

- Games — find values or positions in sorted game data.

- Contact lists — quickly locate a name when contacts are sorted alphabetically.

- Finding a number — search for a value in a large sorted collection.

- Finding boundaries — find the first or last position where a condition becomes true.

---

# Prerequisites

Binary Search only works on a sorted list.

Example to soarted lists.

- [2, 3, 7, 10, 16]

- [Gaaya , Kavidaf , Kishalani , Liyon , Sangeeth , Subash]

Now that you understand how these things works, the best way to solidify your learning is to write the algorithm yourself!

---

# Example

```
List = [ 20 , 34 , 46 , 50 , 67 , 78 , 84]
index =   0   1     2    3    4    5    6
```
JARWIS wants "67"

Process

Low = 0

High = 6

Middle = (0 + 6) // 2 = 3

Middle value = 50

The target is larger. (67 > 50)

Ignore the left half and middle value.

```
New List = [67 , 78 , 84]
    index = 4     5    6
```
Low = 4

High = 6

Middle = (4 + 6) // 2 = 5

Middle value = 78

The target is smaller. (67 < 78)

Ignore the right half and middle value.

```
New List = [67]
    index =  0
```

Target Found !

#python implementation

```python
def binary_search(list, target):
    low = 0
    high = len(list) - 1

    while low <= high:
        middle = (low + high) // 2

        if list[middle] == target:   
            return middle

        elif list[middle] < target:
            low = middle + 1

        else:
            high = middle - 1

    return -1


my_numbers = [4, 8, 10, 20, 34, 46, 63 , 70]

result = binary_search(my_numbers, 46)

if result != -1:                           
    print("Found at index:", result)
else:
    print("Not Found")

```

# Time Complexity

| Case | Complexity |
|------|------------|
| Best |  O(1)      |
| Worst |  O(log n)    |

---

# Key Takeaways

- Binary Search only works on sorted data.
- It compares the middle element with the target.
- Half of the remaining elements are discarded after every comparison.
- It is significantly faster than Linear Search for large sorted lists.
- Time complexity is O(log n), making it one of the most efficient searching algorithms.

---

# References

- Harward university

---

⭐ Thanks for reading!

If you found this helpful, feel free to star the repository and follow my learning journey...

