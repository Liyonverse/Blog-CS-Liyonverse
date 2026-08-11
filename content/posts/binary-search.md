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

