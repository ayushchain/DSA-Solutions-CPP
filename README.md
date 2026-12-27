# DSA Solutions in C++

A collection of data structures and algorithms solutions implemented in C++17 by Ayush Raj (NIT Patna, Class of 2027). Each problem is contained in a separate file with runnable tests.

The solutions are organized by topic and document the algorithmic approach and time complexity for each problem.

## How to run

```bash
g++ -std=c++17 -O2 -Wall sliding-window/01-longest-substring-without-repeating.cpp -o /tmp/p1 && /tmp/p1
```

Each file prints `OK` per test case and exits non-zero if any case fails.

## Contents

### Sliding Window
| # | Problem | Status |
|---|---------|--------|
| 01 | Longest Substring Without Repeating Characters | ✅ solved — sliding window + last-seen index, O(n). Note the `"abba"` edge case: left never moves backwards. |
| 02 | Longest Substring with At Most K Distinct Characters | ✅ solved — sliding window + frequency map, O(n) |
| 03 | Fruit Into Baskets | ✅ solved — same window with k = 2, O(n) |
| 04 | Longest Repeating Character Replacement | In progress — solution not yet added |

### Trees
| # | Problem | Status |
|---|---------|--------|
| 01 | Validate Binary Search Tree (LeetCode 98) | ✅ solved — DFS + bounds propagation, O(n). Note: parent-only checks pass [10,5,15,null,null,6,20]; bounds catch it. |

### Arrays & Sorting
| # | Problem | Status |
|---|---------|--------|
| 01 | Max Chunks To Make Sorted II (LeetCode 768) | ✅ solved — sorting + frequency balance, O(n log n). The max-so-far approach used for problem 769 does not apply here because duplicates are allowed. |

### Dynamic Programming
| # | Problem | Status |
|---|---------|--------|
| 01 | Palindrome Partitioning II (LeetCode 132) | ✅ solved — palindrome table + minimum-cuts DP, O(n²). Note: dp[0] = −1 makes a fully-palindromic string give 0 cuts. |

## Planned Topics

Additional problems are planned for two pointers, trees, and dynamic programming, followed by stacks and queues, linked lists, binary search, heaps, backtracking, and graphs.
