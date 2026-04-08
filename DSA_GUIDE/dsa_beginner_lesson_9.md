# Beginner Lesson 9: Navigating the Maze (DFS vs. BFS)

Back in Lesson 4, we learned that a **Graph** is just a giant web of connected dots (like cities on Google Maps or friends on Facebook). 

But how does your GPS actively *explore* that map to find you the best route? How do you search a Graph?

There are two legendary strategies for exploring.

---

## 1. Depth-First Search (The "Run blindly into the dark" Strategy)

Depth-First Search (DFS) is exactly what it sounds like. You prioritize going as *deep* as possible over everything else.

### The Analogy: The Hedge Maze
Imagine you are trapped inside a massive physical hedge maze. 
1. You run forward until you come to a fork in the path.
2. You pick the left path. 
3. You run as fast and as aggressively as you possibly can down that specific path, ignoring all other options, until you physically smack your face into a dead-end wall.
4. Once you hit the dead end, you turn around, retrace your steps backward to the last fork you saw, and try the right path instead.

### The Code Secret
Because you constantly have to "retrace your steps backward" when you hit a dead end, DFS secretly relies on a **Stack** (Remember the "Undo button" from Lesson 3?). Your computer just stacks your footprints up, and when you get stuck, it pops them off the stack to walk backwards.

### When do we use DFS?
* Figuring out if an exit to a maze actually exists.
* Playing Chess against an AI line: The computer uses DFS to simulate playing one specific attack sequence 10 moves deep into the future to see if it results in a checkmate, before rewinding and trying a different opening move.

---

## 2. Breadth-First Search (The "Water Ripple" Strategy)

Breadth-First Search (BFS) is the exact opposite. Instead of running recklessly down one single path, it moves slowly and fairly in all directions at once.

### The Analogy: Dropping a pebble in a pond
Imagine dropping a pebble into a calm lake. 
1. The water creates a tiny ripple that expands exactly 1 foot in all directions.
2. Then it expands 2 feet in all directions.
3. Then 3 feet... expanding outward level by level.

BFS does not run down miles of road. It checks all the locations that are exactly 1 mile away from you. Then it checks all the locations that are 2 miles away. Then 3 miles. 

### The Code Secret
Because BFS must be absolutely fair and process everything level by level, it relies on a **Queue** (The "first-in, first-out line" from Lesson 3). It puts all the locations that are 1 mile away in a line and checks them before anyone else is allowed to be checked.

### When do we use BFS? (The Shortest Path Rule)
If you ever want the **Shortest Path** to a target, you *must* use BFS. 

Think about looking for a coffee shop on your GPS. If you used the "Maze (DFS)" strategy, you might accidentally drive 100 miles aggressively down a highway looking for a Starbucks, when there was one right behind your house!

With BFS (The Ripple strategy), the very absolute first time the ripple touches *any* coffee shop, you are mathematically guaranteed it is the closest one on earth, because all the longer routes simply haven't rippled out far enough yet!

---

### The Big Takeaway

If an interview problem asks: *"Is there a path from A to B?"* or *"Explore every possible chess move"*, you use **DFS (The Maze Runner)**. 

If a problem asks: *"What is the SHORTEST path from A to B?"* or *"Find my closest mutual friend"*, you use **BFS (The Water Ripple)**.
