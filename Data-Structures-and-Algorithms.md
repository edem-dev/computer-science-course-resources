# ⚙️ Course 4: Data Structures and Algorithms

## Overview
Introduces methods for organizing data and solving computational problems efficiently.  
Focuses on both theoretical analysis and practical implementation in **C**, **C++**, or **Python**.

## Prerequisites
- Programming fundamentals  
- Mathematical reasoning  
- Understanding of recursion  

## Core Topics
- Arrays, Linked Lists, Stacks, Queues  
- Trees (Binary, AVL, B-trees)  
- Graphs and traversals  
- Sorting and searching algorithms  
- Complexity analysis (**Big-O notation**)  

## Recommended Resources
- [Algorithms by Jeff Erickson (Free Book)](https://jeffe.cs.illinois.edu/teaching/algorithms/book/Algorithms-JeffE.pdf)  
- [An Open Guide to Data Structures and Algorithms](https://open.umn.edu/opentextbooks/textbooks/an-open-guide-to-data-structures-and-algorithms)

## Common Challenges & How to Handle Them

| Challenge | Strategy |
|---|---|
| Hard to visualize structures | Use visualizers like **VisuAlgo** or **Algorithm Tutor** |
| Getting stuck in recursion | Trace calls on paper before coding |
| Time complexity confusion | Practice with simple examples first |
| Forgetting implementations | Write each structure from scratch weekly |


---

## How to Use This File
- Review the Overview and Core Topics.
- Follow the Weekly Roadmap for a practical 8‑week plan.
- Do one Lab and several practice problems weekly; pick a Mini‑Project by Week 4.
- Use the Patterns & Cheat Sheet during interviews or exams.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Core Topics](#core-topics)
- [Recommended Resources](#recommended-resources)
- [Common Challenges & How to Handle Them](#common-challenges--how-to-handle-them)
- [Learning Outcomes](#learning-outcomes)
- [Weekly Roadmap](#weekly-roadmap)
- [Patterns & Cheat Sheet](#patterns--cheat-sheet)
- [Labs and Exercises](#labs-and-exercises)
- [Mini Projects](#mini-projects)
- [FAQ](#faq)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Learning Outcomes
You will be able to:
- Analyze time/space complexity using Big‑O/Θ/Ω.
- Implement core data structures and classic algorithms from scratch.
- Choose appropriate structures/algorithms for problem constraints.
- Derive and prove correctness for simple algorithms.
- Reason about recursion, invariants, and greedy/dynamic programming.

## Weekly Roadmap
- Week 1: Arrays, strings, asymptotic analysis, two‑pointers.
- Week 2: Stacks/queues, hashing, sliding window, prefix sums.
- Week 3: Linked lists, fast/slow pointers, cycle detection.
- Week 4: Recursion, divide‑and‑conquer, master theorem.
- Week 5: Trees (BST/AVL), traversals (DFS/BFS), heaps/priority queues.
- Week 6: Graphs: representations, BFS/DFS, Dijkstra, topological sort.
- Week 7: Greedy vs DP; knapsack, LIS, coin change, intervals.
- Week 8: Sorting internals (quick/merge/heap), selections, review set.

## Patterns & Cheat Sheet

Common complexities:
```
O(1) < O(log n) < O(n) < O(n log n) < O(n^2) < O(2^n) < O(n!)
```

Pseudocode templates:
```
# Two pointers (sorted array sum)
i <- 0; j <- n-1
while i < j:
  s <- a[i] + a[j]
  if s == target: return (i, j)
  if s < target: i++ else: j--

# BFS
queue <- [start]
visited <- {start}
while queue not empty:
  v <- queue.pop_front()
  for u in neighbors(v):
    if u not in visited:
      visited.add(u); queue.push_back(u)

# DP (bottom-up)
dp[0] <- base
for i in 1..n:
  dp[i] <- combine(dp[i-1], ...)
```

## Labs and Exercises
- Lab 1: Implement stack/queue/hash map (with open addressing) from scratch.
- Lab 2: Build a binary search tree with insert/search/delete + inorder traversal.
- Lab 3: Implement Dijkstra using a binary heap; compare with adjacency matrix.
- Lab 4: Solve LIS (n log n) and explain patience sorting intuition.
- Exercise set: 25 problems across arrays, graphs, DP; track time/space and edge cases.

## Mini Projects
- Pathfinding visualizer (BFS/DFS/Dijkstra/A*).
- Text autocomplete using a trie with frequency counts.
- Scheduler: interval merging and conflict detection tool.

## FAQ
- Q: Should I memorize all algorithms?
  A: Memorize core patterns and practice deriving; focus on reasoning and invariants.
- Q: How to pick between greedy and DP?
  A: Try greedy with an exchange argument; if it fails, model subproblems and optimal substructure.

## Glossary
- Invariant: A property that holds before and after every loop iteration.
- Stable sort: Preserves order of equal keys.
- Relaxation: Updating a shortest‑path estimate in graph algorithms.
- Topological order: Linear ordering of DAG nodes respecting edges.

## Contributing
Add practice problems with difficulty tags and solutions. Ensure pseudocode blocks render cleanly.

> Last updated: 2025-11-12
