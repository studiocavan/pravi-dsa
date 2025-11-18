# Problem-Solving Patterns

## Overview

This guide teaches you to recognize and apply common problem-solving patterns. Each pattern represents a general approach that can be applied to multiple problems.

## Pattern Recognition Framework

When you see a problem, ask yourself:

### 1. What is the input structure?
- Array/String → Consider Sliding Window, Two Pointers, Binary Search
- LinkedList → Consider Fast/Slow Pointers, Reversal
- Tree → Consider DFS, BFS
- Graph → Consider DFS, BFS, Union Find, Topological Sort
- Numbers in range [1, n] → Consider Cyclic Sort

### 2. What is the problem asking for?
- Contiguous subarray/substring → Sliding Window
- Pairs with condition → Two Pointers
- Cycle detection → Fast & Slow Pointers
- Overlapping intervals → Merge Intervals
- Top K elements → Heap
- Next greater/smaller → Monotonic Stack
- Prefix matching → Trie
- Optimal solution → Dynamic Programming
- All combinations/permutations → Backtracking

### 3. What are the constraints?
- Sorted array → Binary Search
- Small constraints (n ≤ 20) → Backtracking, Bitmask DP
- Need O(1) space → Two Pointers, Cyclic Sort
- Need O(log n) time → Binary Search, Balanced BST

## Pattern Difficulty

### Easier Patterns (Learn First)
- Two Pointers
- Sliding Window
- Binary Search
- Tree BFS/DFS
- HashMap/HashSet techniques

### Intermediate Patterns
- Fast & Slow Pointers
- Merge Intervals
- Backtracking
- Heap
- Monotonic Stack
- Trie

### Advanced Patterns
- Dynamic Programming
- Graph Algorithms (Union Find, Dijkstra, Topological Sort)
- Advanced DP (Bitmask, Digit, Tree DP)
- Segment Trees, Fenwick Trees

## Study Plan

1. **Week 1-2**: Master basic patterns (Two Pointers, Sliding Window, Binary Search)
2. **Week 3-4**: Tree and Graph traversals (BFS, DFS)
3. **Week 5-6**: Intermediate patterns (Heap, Backtracking, Intervals)
4. **Week 7-8**: Dynamic Programming fundamentals
5. **Week 9-10**: Advanced graphs and complex DP
6. **Week 11-12**: Mix patterns and practice real interview problems

## Tips for Pattern Recognition

1. **Start with brute force**: Understand the problem first
2. **Identify bottlenecks**: Where is the brute force slow?
3. **Look for patterns**: Does the bottleneck match a known pattern?
4. **Apply the pattern**: Use the template and adapt to the problem
5. **Optimize**: Can you combine patterns or reduce complexity?

## Common Pattern Combinations

- **Sliding Window + HashMap**: Longest substring problems
- **Binary Search + Greedy**: Minimize/maximize problems with search space
- **DFS + Memoization**: Tree DP, graph optimization
- **Heap + HashMap**: Top K frequent elements
- **Two Pointers + Sorting**: 3Sum, 4Sum problems
- **Trie + DFS**: Word search, prefix problems

## Next Steps

Choose a pattern from the list below and start learning:

- [Sliding Window](sliding-window.md)
- [Two Pointers](two-pointers.md)
- [Dynamic Programming](dynamic-programming.md)
- [Graph Algorithms](graph-algorithms.md)

Each pattern guide includes:
- Core concept explanation
- Template code in Python, Java, and Kotlin
- Time and space complexity analysis
- Example problems
- Common variations
