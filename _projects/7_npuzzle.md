---
layout: page
title: N-Puzzle Game
description: Sliding Puzzle Game using A* Search Algorithm and C Programming
img: assets/img/projects/npuzzle.svg
importance: 1
category: fun
---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/npuzzle.svg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### About Sliding Puzzle Game

For easier understanding, the 15 Puzzle is a sliding puzzle. It has 15 square tiles numbered 1 to 15 in a frame that is 4 tile positions high and 4 tile positions wide, with one unoccupied position (tile 0). Tiles in the same row or column of the open position can be moved by sliding them horizontally or vertically, respectively. The goal of the puzzle is to place the tiles in numerical order (from left to right, top to bottom).

### About A* Search Algorithm

A* is a graph traversal and pathfinding algorithm, which is used in many fields of Computer Science because of its completeness, optimality, and optimal efficiency. Given a weighted graph, an initial node and a goal node, the algorithm finds the shortest path (with respect to the given weights) from source to goal.

My work is optimal because I run a Math snippet beforehands to check if the puzzle is valid or not. If it does not exist a solution, we do not need to waste time running our algorithm.


{% raw %}

```c
int get_inversion_count(int user_input[], int N) {
    int inv_count = 0, left, right;
	for (int i = 0; i < N*N-1; i++) {
		left = user_input[i];
		for (int j = i + 1; j < N*N; j++) {
			right = user_input[j];
			if (left && right && left > right) inv_count++;
		}
	}
	return inv_count;
}

int cnt = get_inversion_count(user_input, N); /* Check Solvable? */
if (N % 2 == 0) {
    if (!((start->zero_row % 2 == 0 && cnt % 2 == 1) || (start->zero_row % 2 == 1 && cnt % 2 == 0))) {
        printf("NO SOLUTION.\n");
        continue;
    }
} else if (N % 2 == 1) {
    if (!(cnt % 2 == 0)) {
        printf("NO SOLUTION.\n");
        continue;
    }
}
```

{% endraw %}
