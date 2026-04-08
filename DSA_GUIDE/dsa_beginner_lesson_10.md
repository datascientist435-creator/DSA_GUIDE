# Beginner Lesson 10: Dynamic Programming (Remember the Past)

This is it. The final boss. 

"Dynamic Programming" (DP) is the single most terrifying phrase to beginner coders. People write entire textbooks on the math behind it. But if we stick to our human mindset, the core concept is actually the most relatable thing in the world:

**Remembering the past so you don't repeat your mistakes.**

---

## The Problem: The Fibonacci Nightmare
In the Fibonacci sequence, every number is simply the sum of the two numbers before it.
The sequence goes: `0, 1, 1, 2, 3, 5, 8, 13, 21...`

Let's ask a computer to find the 100th Fibonacci number using basic Recursion (the technique we learned in Lesson 3 where a function asks the guy in front of him for the answer).

1. To find the 100th number, the computer says: *"I need to calculate the 99th and 98th numbers."*
2. To calculate the 99th number, the computer says: *"I need to calculate the 98th and 97th numbers."*

**Do you see the massive problem?** 
The computer is going to calculate the *entire sequence* for the 98th number **twice!** 
When doing the math for the 97th number, it calculates it **four times**. 
For the 96th number, it calculates it **eight times**.

By the time the computer is trying to find the 100th Fibonacci number, the computer is doing the exact same math, from scratch, *trillions of times*. A simple math problem will cause your computer to freeze and simply give up.

---

## The Solution: Give it a Memory (Memoization)

Dynamic Programming fixes this stupidity with one extremely simple rule, combining a few tools we already know.

We give the computer a **Hash Table** (The "Smart Notepad" from Lesson 1), and we establish a hard rule: **Never do the exact same math twice.**

1. The computer calculates the 3rd Fibonacci number. It writes the answer on the notepad.
2. It calculates the 4th. It writes it down on the notepad.
3. Fast forward. The computer is trying to calculate the 99th number. It needs the answer to the 98th number...
4. Instead of recalculating the entire tree of math from scratch, it *checks the notepad!* It sees the answer to the 98th number brilliantly sitting right there, already solved. It grabs it instantly.

A problem that would have taken the computer 30,000 years to solve the "Dumb" way, now takes exactly `0.001` seconds using Dynamic Programming. 

**Dynamic Programming is nothing more than breaking a giant problem down, and writing down the answers to the small pieces so you don't have to keep doing them over and over.**

---

## Master Recap

You have officially conquered the core concepts underlying the entire world of Data Structures and Algorithms! 

If you hold these human analogies in your head, the code becomes easy:
* You use a **Hash Table** (A Notepad) when you need instant lookups.
* You use **Two Pointers** (Two Fingers) or a **Sliding Window** (Cardboard) to scan arrays insanely fast without using extra memory.
* You use a **Stack** (Pancakes) when you need an 'Undo' button, and a **Queue** (Rollercoaster line) when you need absolute fairness.
* You use **Trees** (CEOs) to organize data for fast searching, and **Graphs** (Facebook Webs) to map out relationships.
* You use **DFS** (Maze Runner) to run deep into a puzzle to find an exit, and **BFS** (Water Ripple) to find the absolute shortest path.
* And you use **Dynamic Programming** (A Notepad + Memory) to stop your code from doing the same math twice!
