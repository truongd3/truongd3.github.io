---
layout: post
title: 15 Common DSA Patterns for Tech Interviews
date: 2026-12-21
description: an example of a blog post with table of contents on a sidebar
tags: cs swe interview dsa coding leetcode
categories: Computer-Science
giscus_comments: false
related_posts: false
toc:
  sidebar: left
featured: true
pretty_table: true
authors:
  - name: Truong Dang
    url: "https://www.linkedin.com/in/2dt"
    affiliations:
      name: OSU, NJIT
---

For students at a 67 level or above, understanding the problem descriptions and solving the problems on LeetCode is generally easy. I either didn't find it difficult brainstorming the approach, data structures, or algorithms because I know exactly the topics of the question I'm working on. But I used struggle during interviews. This is because I tried to solve every problem differently instead of recognizing patterns. So, I decided to break down DSA into clear patterns and master each one, interviews become much more manageable. Therefore, I've compiled the complete list of patterns students absolutely need to know!

## Pattern 1: Sliding Window

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 2: Prefix Sum

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 3: Two Pointers

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 4: Fast & Slow Pointers

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 5: LinkedList In-place Reversal

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 6: Monotonic Stack

### Why Important:

Monotonic stack maintains elements in increasing or decreasing order, allowing you to find next/previous greater/smaller elements efficiently. This pattern transforms $O(N^2)$ brute force solutions into $O(N)$. It's particularly elegant once you understand when to push/pop.

### General:

A **stack** is a linear data structure that follows the **LIFO (Last In, First Out)** rule.

| Operation | Description | Time complexity |
| :----------- | :----------- | :-----------: |
| Push | Add an item to the top | $O(1)$ |
| Pop | Remove the top item | $O(1)$ |
| Peek/Top | View the top item | $O(1)$ |

A **monotonic stack** is a stack whose elements stay in either increasing or decreasing order from bottom to top.

### When to Use:

- Next greater/smaller element
- Previous greater/smaller element
- Histogram, temparature, stock span problems
- Matching pairs, like parentheses, brackets, or HTML tags
- Undo operations

### Key Technique:

- Increasing stack: Pop when `current > stack.top()`
- Decreasing stack: Pop when `current < stack.top()`
- Store indices rather than values for more info

### Practice Problems:

{% details Practice problems %}
- [496. Next Greater Element I](https://leetcode.com/problems/next-greater-element-i)
- [503. Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii)
- [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures)
- [901. Online Stock Span](https://leetcode.com/problems/online-stock-span)
- [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums)
- [2104. Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges)
- [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram)
- [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water)
{% enddetails %}

## Pattern 7: Top K Elements

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 8: Overlapping Intervals

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 9: Binary Search

### Why Important:

### General:

## Pattern 10: Binary Tree Traversal


## Pattern 11: Depth-First Search (DFS)

### Why Important:

DFS is your go-to for tree problems, graph cycle detection, path finding, and exploring all possibilities. DFS is particularly elegant with recursion and forms the basis for backtracking problems.

### General:

DFS is a graph/tree traversal algorithm that explores as far as possible. We start at a node and move to one of its unvisited neighbors. From there, we move to another unvisited neighbor, and keep going as deep as we can.

#### Core Mechanics:

- Data structure: **stack** (LIFO, typically regular `[]` in Python). Can implement recursion or iterative.
- Visited tracking
- Time complexity: $O(V + E)$ for _adjacency lists_. $O(V^2)$ for _adjacency matrices_.
- Space complexity: $O(V)$

### When to Use:

- Tree depth/height, path sum problems
- Cycle detection
- Connected components
- Topological sort
- Graph coloring

### Key Technique:

- Decide when to add node to stack
- Mark visited
- Process current node. This can be anything, depend on the problem requirement
- Visit next neighbors
- (Unmark visited if backtracking needed)

#### Recursion Implementation:

```python
def dfs(graph, node, visited):
  visited[node] = True # mark visited
  print(node, end=" ") # process current node

  for neighbor in graph[node]:
    if not visited[neighbor]:
      dfs(graph, neighbor, visited)
```

#### Iterative Implementation:

If you are beginner, stick to this method. I personally prefer iterative implementation.

```python
def dfs(graph, start):
  visited = [False] * len(graph)
  stack = [start]

  while stack:
    node = stack.pop()
    if visited[node]:
        continue

    visited[node] = True # mark visited
    print(node, end=" ") # process current node

    for neighbor in graph[node]:
        if not visited[neighbor]:
            stack.append(neighbor)
```

### Practice Problems:

{% details Practice problems %}
- [200. Number of Islands](https://leetcode.com/problems/number-of-islands)
- [417. Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow)
- [207. Course Schedule](https://leetcode.com/problems/course-schedule)
- [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii)
- [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix)
- [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree)
- [112. Path Sum](https://leetcode.com/problems/path-sum)
- [133. Clone Graph](https://leetcode.com/problems/clone-graph)
- [690. Employee Importance](https://leetcode.com/problems/employee-importance)
{% enddetails %}

## Pattern 12: Breadth-First Search (BFS)

### Why Important:

BFS is your go-to for shortest paths in unweighted graphs, level-order tree traversals, and nearest-neighbor exploration. Because it expands layer by layer, the first time you reach a target node is guaranteed to use the fewest edges.

### General:

BFS is a graph/tree traversal algorithm that explores as broadly as possible before going deeper. We start at a node, visit all of its immediate unvisited neighbors, then move to their unvisited neighbors, expanding outward like ripples in a pond.

#### Core Mechanics:

- Data structure: **queue** (FIFO, typically `collections.deque` in Python)
- Visited tracking
- Time complexity: $O(V + E)$ for adjacency lists. $O(V^2)$ for adjacency matrices.
- Space complexity: $O(V)$

### When to Use:

- Shortest path in unweighted graph
- Level-order traversal
- Minimum steps/moves problems
- Connected components
- "Nearest" problems

### Key Technique:

- Decide when to add node to queue
- Mark visited
- Pop from the front of the queue
- Process current node. This can be anything, depend on the problem requirement
- Enqueue unvisited neighbors and mark them visited right away (optionally track `level` or `parent` for shortest-path reconstruction)

```python
def bfs(graph, start):
  visited = [False] * len(graph)
  queue = deque([start])
  visited[start] = True # mark visited

  while queue:
    node = queue.popleft()
    print(node, end=" ") # process current node

    for neighbor in graph[node]:
      if not visited[neighbor]:
        visited[neighbor] = True # mark visited before pushing
        queue.append(neighbor)
```

### Practice Problems:

{% details Practice problems %}
- [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal)
- [112. Path Sum](https://leetcode.com/problems/path-sum)
- [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges)
- [542. 01 Matrix](https://leetcode.com/problems/01-matrix)
- [1091. Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix)
- [286. Walls and Gates](https://leetcode.com/problems/walls-and-gates)
- [127. Word Ladder](https://leetcode.com/problems/word-ladder)
- [2812. Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid)
{% enddetails %}

## Pattern 13: Matrix Traversal

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems:

## Pattern 14: Backtracking

### Why Important:

### General:

## Pattern 15: Dynamic Programming

### Why Important:

### General:

### When to Use:

### Key Technique:

### Practice Problems: