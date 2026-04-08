# Beginner Lesson 6: From Human Words to Computer Code

We’ve spent 5 lessons talking entirely about how a human thinks through problems. Now, it's time to learn how to translate those human thoughts into language a computer understands.

We are going to use **Python**. We use Python because out of all the programming languages, it reads the most like plain English!

## The Translation Dictionary
Whenever you map out a strategy in your head, here is how you translate it to code:
* **"A list of items"** translates to brackets: `[1, 2, 3]` (This creates an **Array**).
* **"A smart notepad"** translates to: `set()` or `{}` (This creates a **Hash Table/Set**).
* **"Look at every item one by one"** translates to: `for item in list:` (This creates a **Loop**).
* **"Ask a question"** translates to: `if item == target:` (This creates an **If-Statement**).

Let's put this into action!

---

## 1. Finding the Biggest Number (The Index Card Flip)
Remember the scenario from Lesson 1? You have cards on a table, and you flip them over one by one, holding the biggest number in your head. 

Here is exactly how that looks in Python. Notice how it reads almost like a human sentence:

```python
# 1. We put the cards on the table. (Create an Array)
cards = [3, 1, 9, 4, 7]

# 2. We put the very first card in our head to start. (Create a Variable)
highest_in_my_head = cards[0] 

# 3. We look at every single card on the table, one by one. (Create a Loop)
for current_card in cards:

    # 4. We ask: Is the card I'm holding bigger than the one in my head?
    if current_card > highest_in_my_head:
        
        # 5. If it is, forget the old number and put this new one in my head!
        highest_in_my_head = current_card

# 6. Once the loop finishes, tell me the answer.
print("The highest is:", highest_in_my_head)
```

---

## 2. The Ultimate Test: The "Two Sum" Problem

If you interview for a junior coding job at a company like Google or Amazon, there is a 90% chance they will ask you the "Two Sum" problem. It is the holy grail of beginner DSA.

**The Problem:** You are given an array of numbers. I give you a `target` number. Find the **two** numbers in the array that add up to the target.
* **The Array:** `[2, 7, 11, 15]`
* **The Target:** `9`
* *(The answer we want is 2 and 7).*

### The Slow Way (Linear Search)
You could pick up the `2`, add it to `7`, then add it to `11`, then to `15`. Then pick up the `7`, add it to `11`... this takes way too long!

### The Smart Way (Using a Hash "Notepad")
You hold a smart notepad in one hand.
1. You look at the `2`. You think: *"I need to reach 9. So I am desperately looking for a 7."*
2. You check your notepad. Did you write down a 7 earlier? No, the notepad is empty.
3. You write down the `2` on the notepad so you remember you saw it, and move on.
4. You look at the `7`. You think: *"I need to reach 9. So I am desperately looking for a 2."*
5. You check your notepad. **"Hey! I wrote down a 2 just a second ago!"** 
6. Boom. You win!

### The Code Translation
Here is that exact logic written in Python:

```python
def two_sum(numbers, target):
    # 1. Create a blank smart notepad (A Hash Dictionary)
    notepad = {} 
    
    # 2. Look at each number one by one
    for current_number in numbers:
        
        # 3. Do some quick math. What number do I desperately need?
        # If target is 9, and I'm holding 2... I need a 7.
        number_i_desperately_need = target - current_number 
        
        # 4. Check the notepad! Is the number I need written down?
        if number_i_desperately_need in notepad:
            print("I found the pair! We win!")
            return [number_i_desperately_need, current_number]
            
        # 5. If it's not on the notepad, write down the number I am 
        # currently holding so I can use it later.
        notepad[current_number] = True

# Let's test it!
two_sum([2, 7, 11, 15], 9)
```

---

### The Final Takeaway

You just solved "Two Sum", the most famous algorithmic interview question in the world. 

Did you notice that the code itself isn't actually that scary once you write down the human logic in plain English comments first? The hardest part of DSA is never the coding—it is simply slowing down enough to figure out how a human would solve it with index cards and a notebook!
