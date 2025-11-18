# Dynamic Programming Pattern

## When to Use

Use Dynamic Programming (DP) when you need to find an **optimal solution** and the problem has:
1. **Overlapping subproblems** - Same subproblems solved multiple times
2. **Optimal substructure** - Optimal solution can be built from optimal solutions of subproblems

### Key Indicators:
- Optimization problems (min, max, count)
- "Find the number of ways to..."
- "Find the minimum/maximum..."
- Can break into smaller similar subproblems
- Keywords: "optimize", "maximum", "minimum", "count ways"

## DP Approaches

### 1. Top-Down (Memoization)
- Start from the original problem
- Recursively break down into subproblems
- Cache (memoize) results to avoid recomputation

### 2. Bottom-Up (Tabulation)
- Start from base cases
- Build up to the final solution
- Usually more space-efficient

## Core Concept

**Brute Force (Recursion)** → **Memoization** → **Tabulation** → **Space Optimization**

Instead of recalculating same subproblems (exponential time), store and reuse results (polynomial time).

**Time Complexity**: O(n), O(n²), or O(n³) depending on problem
**Space Complexity**: O(n) or O(n²) for DP table, can often be optimized

## Template Code

### Python

```python
# Template 1: Top-Down with Memoization
def dp_top_down(n, memo=None):
    """
    Recursive approach with memoization
    """
    if memo is None:
        memo = {}

    # Base case
    if n <= 1:
        return base_case_value

    # Check if already computed
    if n in memo:
        return memo[n]

    # Recursive relation
    memo[n] = compute_from_subproblems(
        dp_top_down(n-1, memo),
        dp_top_down(n-2, memo)
    )

    return memo[n]


# Template 2: Bottom-Up with Tabulation
def dp_bottom_up(n):
    """
    Iterative approach building from base cases
    """
    if n <= 1:
        return base_case_value

    # Initialize DP table
    dp = [0] * (n + 1)

    # Base cases
    dp[0] = base_case_0
    dp[1] = base_case_1

    # Fill table iteratively
    for i in range(2, n + 1):
        dp[i] = compute_from_subproblems(dp[i-1], dp[i-2])

    return dp[n]


# Example 1: Fibonacci (Classic DP)
def fibonacci_memoization(n, memo=None):
    if memo is None:
        memo = {}

    if n <= 1:
        return n

    if n in memo:
        return memo[n]

    memo[n] = fibonacci_memoization(n-1, memo) + fibonacci_memoization(n-2, memo)
    return memo[n]


def fibonacci_tabulation(n):
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[0], dp[1] = 0, 1

    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]

    return dp[n]


def fibonacci_space_optimized(n):
    """Space: O(1) instead of O(n)"""
    if n <= 1:
        return n

    prev2, prev1 = 0, 1

    for i in range(2, n + 1):
        current = prev1 + prev2
        prev2, prev1 = prev1, current

    return prev1


# Example 2: Climbing Stairs
def climb_stairs(n):
    """
    Can climb 1 or 2 steps. How many ways to reach top?
    """
    if n <= 2:
        return n

    dp = [0] * (n + 1)
    dp[1], dp[2] = 1, 2

    for i in range(3, n + 1):
        dp[i] = dp[i-1] + dp[i-2]

    return dp[n]


# Example 3: Coin Change (Minimum coins)
def coin_change(coins, amount):
    """
    Minimum number of coins to make amount
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # Base case: 0 coins for amount 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1


# Example 4: Longest Increasing Subsequence
def length_of_lis(nums):
    """
    Length of longest strictly increasing subsequence
    """
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n  # Each element is a subsequence of length 1

    for i in range(1, n):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)


# Example 5: 0/1 Knapsack
def knapsack(weights, values, capacity):
    """
    Maximum value with weight <= capacity
    """
    n = len(weights)
    # dp[i][w] = max value using first i items with capacity w
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(capacity + 1):
            # Don't take item i-1
            dp[i][w] = dp[i-1][w]

            # Take item i-1 if possible
            if weights[i-1] <= w:
                dp[i][w] = max(
                    dp[i][w],
                    dp[i-1][w - weights[i-1]] + values[i-1]
                )

    return dp[n][capacity]


# Example 6: Longest Common Subsequence
def longest_common_subsequence(text1, text2):
    """
    Length of longest common subsequence
    """
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]
```

### Java

```java
public class DynamicProgramming {

    // Example 1: Fibonacci with Memoization
    public int fibonacciMemo(int n) {
        Map<Integer, Integer> memo = new HashMap<>();
        return fibHelper(n, memo);
    }

    private int fibHelper(int n, Map<Integer, Integer> memo) {
        if (n <= 1) return n;
        if (memo.containsKey(n)) return memo.get(n);

        int result = fibHelper(n-1, memo) + fibHelper(n-2, memo);
        memo.put(n, result);
        return result;
    }

    // Fibonacci with Tabulation
    public int fibonacciTab(int n) {
        if (n <= 1) return n;

        int[] dp = new int[n + 1];
        dp[0] = 0;
        dp[1] = 1;

        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i-1] + dp[i-2];
        }

        return dp[n];
    }

    // Example 2: Climbing Stairs
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i-1] + dp[i-2];
        }

        return dp[n];
    }

    // Example 3: Coin Change
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);
        dp[0] = 0;

        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }

        return dp[amount] > amount ? -1 : dp[amount];
    }

    // Example 4: Longest Increasing Subsequence
    public int lengthOfLIS(int[] nums) {
        if (nums.length == 0) return 0;

        int[] dp = new int[nums.length];
        Arrays.fill(dp, 1);

        for (int i = 1; i < nums.length; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }
        }

        return Arrays.stream(dp).max().getAsInt();
    }

    // Example 5: 0/1 Knapsack
    public int knapsack(int[] weights, int[] values, int capacity) {
        int n = weights.length;
        int[][] dp = new int[n + 1][capacity + 1];

        for (int i = 1; i <= n; i++) {
            for (int w = 0; w <= capacity; w++) {
                dp[i][w] = dp[i-1][w];

                if (weights[i-1] <= w) {
                    dp[i][w] = Math.max(
                        dp[i][w],
                        dp[i-1][w - weights[i-1]] + values[i-1]
                    );
                }
            }
        }

        return dp[n][capacity];
    }

    // Example 6: Longest Common Subsequence
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i-1) == text2.charAt(j-1)) {
                    dp[i][j] = dp[i-1][j-1] + 1;
                } else {
                    dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
                }
            }
        }

        return dp[m][n];
    }
}
```

### Kotlin

```kotlin
// Example 1: Fibonacci with Memoization
fun fibonacciMemo(n: Int, memo: MutableMap<Int, Int> = mutableMapOf()): Int {
    if (n <= 1) return n
    if (n in memo) return memo[n]!!

    memo[n] = fibonacciMemo(n-1, memo) + fibonacciMemo(n-2, memo)
    return memo[n]!!
}

// Fibonacci with Tabulation
fun fibonacciTab(n: Int): Int {
    if (n <= 1) return n

    val dp = IntArray(n + 1)
    dp[0] = 0
    dp[1] = 1

    for (i in 2..n) {
        dp[i] = dp[i-1] + dp[i-2]
    }

    return dp[n]
}

// Example 2: Climbing Stairs
fun climbStairs(n: Int): Int {
    if (n <= 2) return n

    val dp = IntArray(n + 1)
    dp[1] = 1
    dp[2] = 2

    for (i in 3..n) {
        dp[i] = dp[i-1] + dp[i-2]
    }

    return dp[n]
}

// Example 3: Coin Change
fun coinChange(coins: IntArray, amount: Int): Int {
    val dp = IntArray(amount + 1) { amount + 1 }
    dp[0] = 0

    for (i in 1..amount) {
        for (coin in coins) {
            if (coin <= i) {
                dp[i] = minOf(dp[i], dp[i - coin] + 1)
            }
        }
    }

    return if (dp[amount] > amount) -1 else dp[amount]
}

// Example 4: Longest Increasing Subsequence
fun lengthOfLIS(nums: IntArray): Int {
    if (nums.isEmpty()) return 0

    val dp = IntArray(nums.size) { 1 }

    for (i in 1 until nums.size) {
        for (j in 0 until i) {
            if (nums[i] > nums[j]) {
                dp[i] = maxOf(dp[i], dp[j] + 1)
            }
        }
    }

    return dp.maxOrNull() ?: 0
}

// Example 5: 0/1 Knapsack
fun knapsack(weights: IntArray, values: IntArray, capacity: Int): Int {
    val n = weights.size
    val dp = Array(n + 1) { IntArray(capacity + 1) }

    for (i in 1..n) {
        for (w in 0..capacity) {
            dp[i][w] = dp[i-1][w]

            if (weights[i-1] <= w) {
                dp[i][w] = maxOf(
                    dp[i][w],
                    dp[i-1][w - weights[i-1]] + values[i-1]
                )
            }
        }
    }

    return dp[n][capacity]
}

// Example 6: Longest Common Subsequence
fun longestCommonSubsequence(text1: String, text2: String): Int {
    val m = text1.length
    val n = text2.length
    val dp = Array(m + 1) { IntArray(n + 1) }

    for (i in 1..m) {
        for (j in 1..n) {
            dp[i][j] = if (text1[i-1] == text2[j-1]) {
                dp[i-1][j-1] + 1
            } else {
                maxOf(dp[i-1][j], dp[i][j-1])
            }
        }
    }

    return dp[m][n]
}
```

## Common DP Patterns

### 1. Linear DP (1D)
- Fibonacci, Climbing Stairs
- House Robber
- Decode Ways

### 2. 2D DP
- Longest Common Subsequence
- Edit Distance
- 0/1 Knapsack
- Unique Paths

### 3. DP on Strings
- Palindrome problems
- Substring problems
- Edit distance

### 4. DP on Trees
- Diameter of tree
- Maximum path sum
- House Robber III

### 5. State Machine DP
- Stock problems
- Problems with states/conditions

## Practice Problems

### Easy
1. Climbing Stairs
2. House Robber
3. Maximum Subarray
4. Min Cost Climbing Stairs

### Medium
5. Coin Change
6. Longest Increasing Subsequence
7. Longest Common Subsequence
8. Unique Paths
9. Word Break
10. Partition Equal Subset Sum
11. Decode Ways
12. Maximum Product Subarray
13. Jump Game

### Hard
14. Edit Distance
15. Regular Expression Matching
16. Wildcard Matching
17. Best Time to Buy/Sell Stock (all variations)
18. Burst Balloons
19. Minimum Window Subsequence
20. Distinct Subsequences

## DP Problem-Solving Steps

1. **Identify DP**: Check for optimal substructure and overlapping subproblems
2. **Define State**: What does dp[i] or dp[i][j] represent?
3. **Find Recurrence**: How to compute dp[i] from previous states?
4. **Base Cases**: What are the initial values?
5. **Order of Computation**: What order to fill the DP table?
6. **Final Answer**: Where is the answer in the DP table?
7. **Optimize Space**: Can you reduce space complexity?

## Key Insights for Senior Engineers

1. **Recognize DP**: Not all optimization problems are DP (some are greedy)
2. **State Design**: Choosing the right state is crucial
3. **Space Optimization**: Often can reduce 2D to 1D, or use rolling arrays
4. **Trade-offs**:
   - Top-down: Easier to write, may have recursion overhead
   - Bottom-up: More efficient, requires careful ordering
5. **Variants**: Be ready to reconstruct the solution, not just find optimal value

## Common Mistakes

1. Incorrect base case initialization
2. Wrong order of computation (computing before dependencies)
3. Not considering all transitions from current state
4. Off-by-one errors in array indexing
5. Forgetting to handle edge cases (empty input, n=0, etc.)

## Space Optimization Techniques

1. **Rolling Array**: Use only last row/column instead of full 2D array
2. **In-place**: Modify input array if allowed
3. **Two Variables**: For problems like Fibonacci, only need last two values
4. **Reverse Iteration**: Iterate backwards to reuse same array

## Complexity Analysis

| Pattern | Time Complexity | Space Complexity |
|---------|----------------|------------------|
| 1D DP | O(n) | O(n) → O(1) optimized |
| 2D DP | O(n²) or O(mn) | O(mn) → O(n) optimized |
| Knapsack | O(n × capacity) | O(n × capacity) → O(capacity) |
| LCS | O(m × n) | O(m × n) → O(min(m,n)) |
| LIS (DP) | O(n²) | O(n) |
| LIS (Binary Search) | O(n log n) | O(n) |

## Real-World Applications

- Resource allocation and optimization
- Bioinformatics (DNA sequence alignment)
- Financial modeling (optimal investment strategies)
- Game theory (optimal strategies)
- Text processing (autocorrect, spell check)
- Compiler optimization
