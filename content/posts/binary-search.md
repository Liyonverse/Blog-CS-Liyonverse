---
title: "Binary search"
date: 2026-08-11
author: Liyonverse
tags: [Algorithms, Computer Science]
cover: 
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

# Simple Example to understand this

Real-Life Example: Finding Your Locker

Imagine you are standing in front of a row of 7 lockers, and each locker has a name tagged on it. You are trying to find the locker with your name on it.

Here is how you would do it:

- Go to the middle locker. (locker number: 4)

- Check the name: Look at the tag.

- If it has your name, congratulations! You found it, and your search is finished.

- If it has someone else's name, check your name before or after the middle locker. (Using English Alphabatic order)

- If your name will be before the middle locker ignore the second half. (ignore lockers: 4, 5, 6, 7 )

- Now go to the middle locker. (locker number: 2)

- check the name: Look at the tag.

- If it has your name, congratulations! You found it, and your search is finished.

- Else check your name before or after the middle locker.(Using English Alphabatic order)

- You will definetly find it.

That is exactly how Binary Search works! 

---

# Why do we need it?

You might wonder why we need linear search if there are faster algorithms available. Here is why it is so useful:

- Works on unsorted data: Linear search doesn't require your data to be in order. If your list is mixed up, linear search still works!

- Great for small datasets: If you only have a few items (like 10 or 20), linear search is fast enough and requires zero preparation.

- Super easy for beginners: It is the simplest search concept to code and understand.

- The foundation for harder algorithms: Learning linear search first makes it much easier to understand more advanced algorithms, like Binary Search.

Pro Tip for Beginners: Before jumping straight into Binary Search, I highly suggest coding a Linear Search first. It helps build your problem-solving confidence!

---

# Real-World Applications

Where is this algorithm used?

📱 Contact List

Searching a name in a small contact list.

🎵 Music Playlist

Finding a specific song in your playlist.

📚 Library

Searching for a book in a small collection.

🛒 Shopping List

Checking whether an item exists.

🎓 Student Attendance

Finding whether a student's name is present.

🎮 Games

Searching for a player or item in a small inventory.

📝 To-Do Apps

Finding a specific task.

---

# Prerequisites

Before learning this algorithm, you should know:

- Variables
- Lists/Arrays
- Loops (for or while)
- If statements
- Comparison operators (==, <, >)

Now that you understand how these things works, the best way to solidify your learning is to write the algorithm yourself!

---


# Example

Input

```
array [ 20 , 34 , 12 , 50 ]
I need number "12"
```

Process

- Go to fist number
- if the number is "12". finish search and say "Victory!" .else,
- go to next number.
- if the number is "12". finish search and say "Victory!" .
- else do 3rd Line

Output

```
number "12" and Victory!
```

---


# Python Implementation

```python
# mylist = [ 24 , 12 , 30 , 45 , 3 ]

mytarget = 30

count = 0
while (count<len(mylist)):
    if mylist[count] == mytarget:
        print("found at index",count)
        break
    else:
        count += 1 
```

# What's hapenning ?

- mylist and mytarget: We have a list of numbers, and we are looking for the number 30.

- count = 0: We start at index position 0 (the very first item, which is 24).

- while (count < len(mylist)): This tells Python, "Keep looping through the list until you reach the end."

- if mylist[count] == mytarget: Python checks, "Is the current item equal to 30?"

- If YES: It prints where it found it and runs break to instantly stop searching.

- If NO: It goes to else, adds 1 to count (count += 1), and checks the next item in the next loop.

What happens inside each loop?
- Loop 1 (count = 0): Checks 24. Is 24 == 30? No! Moves to next (count = 1).

- Loop 2 (count = 1): Checks 12. Is 12 == 30? No! Moves to next (count = 2).

- Loop 3 (count = 2): Checks 30. Is 30 == 30? Yes!

Result: Prints "found at index 2" and stops completely

# Time Complexity

| Case | Complexity |
|------|------------|
| Best |  O(1)      |
| Worst |  O(n)     |

---

# Advantages

- ✔Easy to understand: It is simple, logical, and great for beginners who are just starting to learn programming.

- ✔Works on any dataset: It doesn't matter if your list is sorted or unsorted—linear search will still find your target item.

- ✔Perfect for small lists: For short lists with just a few items, linear search is fast, simple, and gets the job done without extra setup.

- ✔No extra memory needed: It searches the list directly in place, so it doesn't waste computer memory.


---

# Disadvantages

- ✘Gets slow on large datasets: As the size of your list grows, the time it takes to search increases. If you have 1,000,000 items, it might have to check all         1,000,000 items in the worst case!

- ✘Less efficient than other algorithms: Compared to faster algorithms like Binary Search, linear search is much slower on big lists.



---

# Summary

What it is: Linear search is a simple algorithm that checks items in a list one by one until it finds the target.

When to use it: It is best for small lists or unsorted data.

Pros: Super easy to understand and code.

Cons: Gets very slow as your list gets larger.

Next Step: Once you feel comfortable writing Linear Search, you are ready to learn Binary Search!
---


# References

- Harward university
- Open AI

---

⭐ Thanks for reading!

If you found this helpful, feel free to star the repository and follow my learning journey...
