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

## Pattern 2: Prefix Sum

### Why Important:

### General:

## Pattern 3: Two Pointers

### Why Important:

### General:

## Pattern 4: Fast & Slow Pointers

### Why Important:

### General:

## Pattern 5: LinkedList In-place Reversal

### Why Important:

### General:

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

## Pattern 8: Overlapping Intervals

### Why Important:

### General:

## Pattern 9: Binary Search

### Why Important:

### General:

## Pattern 10: Binary Tree Traversal


## Pattern 11: Depth-First Search (DFS)

### Why Important:

### When to Use:

- Tree depth/height, path sum problems
- Cycle detection
- Connected components
- Topological sort
- Graph coloring

## Pattern 12: Breadth-First Search (BFS)

### Why Important:

## Pattern 13: Matrix Traversal

### Why Important:

### General:

## Pattern 14: Backtracking

### Why Important:

### General:

## Pattern 15: Dynamic Programming

### Why Important:

### General:
