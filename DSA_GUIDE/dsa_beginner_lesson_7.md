# Beginner Lesson 7: The "Two-Pointer" Trick

In the last lesson, we saw how a Hash Table (a smart notepad) can save us from doing a huge, slow "Nested Loop" (the slow way of comparing every single item against every other item). 

But Hash Tables have one downside: they require you to create a physical notepad, which eats up physical memory in your computer. What if your computer is completely out of extra memory, but you still need your code to run blindingly fast? 

Welcome to the second most famous beginner algorithm trick: **The Two-Pointer Technique.**

---

## The Problem: Two-Sum (But Sorted!)

Let's look at the exact same "Two Sum" problem from Lesson 6, but with one massive rule change.

**The Problem:** You have a list of numbers. **They are already perfectly sorted from lowest to highest.** Find two numbers that add up to a Target of `11`.
* **The List:** `[1, 2, 4, 7, 8, 9]`
* **The Target:** `11`
* *(The answer we want is 4 and 7)*

### The "Human Fingers" Solution
Imagine the numbers are written on blocks perfectly lined up on a table. Instead of using a notepad, you are going to use two of your physical fingers (we will call them "pointers").

1. You place your **Left Finger** on the very first block (the lowest number: `1`).
2. You place your **Right Finger** on the very last block (the highest number: `9`).
3. You add whatever your two fingers are touching: `1 + 9 = 10`.

Now, ask a simple logical question: **"Is 10 too small, or too big?"** 
It is too small! We need to reach `11`.

* Because the list is sorted, if we want a *bigger* sum, which finger should we move? 
* If we move the right finger backward (from 9 down to 8), our sum gets even smaller! 
* So, we **must** move our Left Finger one step to the right. (Moving the left finger from `1` to `2`). 
* Let's add them again: `Left (2) + Right (9) = 11`. We win instantly!

*What if our sum was too big? We would just move our Right Finger one step to the left to shrink the sum.*

### The Code Translation
Here is that exact physical finger movement translated into very simple Python:

```python
def two_sum_sorted(numbers, target):
    # 1. Place the left finger at the very beginning (Index 0)
    left_finger = 0 
    
    # 2. Place the right finger at the very end of the list
    right_finger = len(numbers) - 1 
    
    # 3. Keep doing this as long as our fingers haven't crashed into each other
    while left_finger < right_finger:
        
        # 4. Add the two blocks our fingers are currently touching
        current_sum = numbers[left_finger] + numbers[right_finger]
        
        # 5. Did we hit the target exactly? We win!
        if current_sum == target:
            print("Found them!")
            return [numbers[left_finger], numbers[right_finger]]
            
        # 6. If the sum is TOO SMALL, move the left finger one step to the right
        elif current_sum < target:
            left_finger = left_finger + 1
            
        # 7. If the sum is TOO BIG, move the right finger one step to the left
        else:
            right_finger = right_finger - 1
            
    print("No two numbers equal the target.")
```

---

### The Big Takeaway

By just placing two physical fingers on opposite ends of a sorted row, and sliding them inward based on simple *"Too Big / Too Small"* logic, you solved the problem in a single fast sweep. 

And the best part? Because you just used your "fingers" to point at data that was already sitting there, you didn't have to create a Hash Table. **You used ZERO extra memory!** 

This `left_finger` and `right_finger` trick is the secret to solving roughly 30% of all Array and String manipulation interview questions.
