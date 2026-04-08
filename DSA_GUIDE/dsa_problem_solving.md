# DSA Problem Solving Reference Guide

This guide walks through the classic, "must-know" problems for each major Data Structure and Algorithm topic. We'll focus on *how to think* about the problem and *why* the specific data structure or algorithm is the perfect tool for the job.

---

## 1. Arrays & Strings

### The Problem: "Two Sum"
* **Scenario:** You are given an array of numbers and a target number. Find the two numbers in the array that add up to the target.
* **Example:** `nums = [2, 7, 11, 15]`, `target = 9`. (Answer: `2` and `7`)
* **How to think about it:** You *could* check every single combination (slow!). Or, as you walk through the array, you can use a **Hash Table** to remember what numbers you've seen. For each number, you ask: *"Have I already seen the exact number I need to reach the target?"*
* **Why this works:** Hash Tables give you instant lookups. 
```python
def twoSum(nums, target):
    seen = {} # Number we saw -> Its index
    for i, num in enumerate(nums):
        needed = target - num
        if needed in seen:
            return [seen[needed], i] # We found it!
        seen[num] = i # Remember this number for later
```

---

## 2. Linked Lists

### The Problem: "Find the Middle or a Cycle (The Fast & Slow Pointers)"
* **Scenario:** You have a Linked List, but you don't know how long it is. How do you find the exact middle in one pass? Or, how do you know if the list loops back on itself endlessly (a cycle)?
* **How to think about it:** Imagine two runners on a track. The "Slow" runner takes 1 step at a time. The "Fast" runner takes 2 steps at a time. 
    * To find the middle: By the time the Fast runner reaches the end of the list, the Slow runner will be exactly in the middle!
    * To find a cycle: If it's a loop, the Fast runner will eventually "lap" the Slow runner and they will land on the exact same spot.
* **Why this works:** We avoid having to count the entire list first, saving time and memory.

---

## 3. Stacks

### The Problem: "Valid Parentheses"
* **Scenario:** You are building a code editor. You need to check if a string of brackets `({[]})` is closed in the correct order. `([{]})` is invalid.
* **How to think about it:** As you read left to right, every time you see an "open" bracket (`(`, `[`, `{`), you toss it onto the **Stack**. Every time you see a "closing" bracket, you look at the top of the stack. If it matches, pull it off. If it doesn't match, or the stack is empty, it's invalid!
* **Why this works:** Stacks are Last-In, First-Out. The *most recently opened* bracket MUST be the *first one closed*.
```python
def isValid(s):
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    
    for bracket in s:
        if bracket in pairs.values(): # It's an open bracket
            stack.append(bracket)
        elif bracket in pairs: # It's a closing bracket
            if not stack or stack.pop() != pairs[bracket]:
                return False
    return len(stack) == 0 # Valid if stack is completely empty at the end
```

---

## 4. Hash Tables

### The Problem: "Contains Duplicate"
* **Scenario:** Given a list of numbers, return True if any value appears at least twice.
* **Example:** `[1, 2, 3, 1]` -> True.
* **How to think about it:** Throw everything into a Hash Set (a Hash Table that only stores keys, not values). A Set automatically rejects duplicates. If the size of your final Set is smaller than your original list, you know duplicates were swallowed up!
* **Why this works:** Sets have instant `O(1)` checking to see if an item already exists.

---

## 5. Trees

### The Problem: "Maximum Depth"
* **Scenario:** You have a massive folder structure (a Tree). You need to find out how many folders deep the furthest nested file is.
* **How to think about it (Recursion):** You ask the main parent folder: "How deep are you?" 
It responds: "I don't know, let me ask my left sub-folder and my right sub-folder, find out whichever is bigger, and add 1 for myself." This repeats down to the bottom.
* **Why this works:** Trees are naturally recursive. A sub-tree is treated exactly the same way as the main tree.
```python
def maxDepth(root):
    if not root: # We hit a dead end
        return 0
    # Ask the left and right branches how deep they go
    left_depth = maxDepth(root.left)
    right_depth = maxDepth(root.right)
    
    # Return the bigger path, plus 1 (for the current folder)
    return max(left_depth, right_depth) + 1
```

---

## 6. Graphs

### The Problem: "Number of Islands"
* **Scenario:** You are given a grid map of `1`s (Land) and `0`s (Water). You want to count how many separate islands there are.
* **Example Grid:**
```text
1 1 0 0
1 0 0 0
0 0 1 1
```
*(Answer: 2 islands)*
* **How to think about it:** This is a classic Depth-First Search (DFS) problem. You scan the grid. The moment you find a `1` (Land), you have found an island! You increase your island count. BUT, before you move on, you run an algorithm to "infect" or "sink" that entire island by turning that `1`, and all connected `1`s, into `0`s. That way, you don't double-count it later!
* **Why this works:** DFS is perfect for exploring everything connected to a specific starting point.

---

## 7. Algorithms: Searching (Binary Search)

### The Problem: "Find a book in the library"
* **Scenario:** Find the number 7 in: `[1, 3, 4, 6, 7, 9, 11]`
* **How to think about it:** Instead of checking each number, check the exact middle number (`6`). Is `7` bigger or smaller? It's bigger! Since the array is sorted, we can completely ignore everything to the left of `6`. Now check the middle of what's left.
* **Why this works:** It cuts the problem size directly in half every single step. Searching 1 million items takes a maximum of 20 guesses.

---

## 8. Algorithms: Dynamic Programming

### The Problem: "Climbing Stairs"
* **Scenario:** You are climbing a staircase. It takes `n` steps to reach the top. Each time you can either take 1 step or 2 steps. How many distinct ways can you climb to the top?
* **How to think about it:** To reach step 5, you MUST have either jumped from step 4 (taking a 1-step leap) OR jumped from step 3 (taking a 2-step leap). 
So, `Ways to reach 5 = (Ways to reach 4) + (Ways to reach 3)`. 
Instead of calculating from the top down, you start from step 1 and build upwards, remembering the answers to the previous two steps as you go up. This is essentially the Fibonacci sequence!
* **Why this works:** We avoid re-calculating the same massive branches by remembering the small solutions we already figured out (Dynamic Programming).
