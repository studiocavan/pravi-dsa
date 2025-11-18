# Sliding Window Pattern

## When to Use

Use the sliding window pattern when you need to find a **contiguous subarray or substring** that satisfies certain conditions.

### Key Indicators:
- Problem involves arrays or strings
- Looking for contiguous sequence (subarray/substring)
- Need to find min/max/longest/shortest length
- Keywords: "contiguous", "subarray", "substring", "window"

## Pattern Types

### 1. Fixed-Size Window
Window size is constant, slide one element at a time.

### 2. Dynamic-Size Window
Window size changes based on conditions.

## Core Concept

Instead of checking every possible subarray (O(n²) or O(n³)), maintain a window and slide it:
- **Expand**: Add elements to the right
- **Shrink**: Remove elements from the left
- **Update**: Track the optimal result

**Time Complexity**: O(n) - each element visited at most twice
**Space Complexity**: O(1) to O(k) - depending on auxiliary data structures

## Template Code

### Python

```python
def sliding_window_template(arr, k):
    """
    Generic sliding window template
    arr: input array/string
    k: window size (for fixed) or target condition (for dynamic)
    """
    left = 0
    window_state = {}  # Track window state (sum, count, etc.)
    result = 0  # Or float('inf'), [], etc.

    for right in range(len(arr)):
        # Expand window: add arr[right] to window
        # Update window_state

        # Shrink window if condition violated
        while window_needs_shrinking:
            # Remove arr[left] from window
            # Update window_state
            left += 1

        # Update result with current window
        result = update_result(window_state)

    return result


# Example: Maximum sum subarray of size k (Fixed Window)
def max_sum_subarray(arr, k):
    window_sum = 0
    max_sum = float('-inf')
    left = 0

    for right in range(len(arr)):
        window_sum += arr[right]

        # When window reaches size k
        if right >= k - 1:
            max_sum = max(max_sum, window_sum)
            window_sum -= arr[left]
            left += 1

    return max_sum


# Example: Longest substring with at most K distinct characters (Dynamic Window)
def longest_substring_k_distinct(s, k):
    char_count = {}
    max_length = 0
    left = 0

    for right in range(len(s)):
        # Expand window
        char_count[s[right]] = char_count.get(s[right], 0) + 1

        # Shrink window if more than k distinct
        while len(char_count) > k:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

### Java

```java
public class SlidingWindow {

    // Generic template
    public int slidingWindowTemplate(int[] arr, int k) {
        int left = 0;
        Map<Integer, Integer> windowState = new HashMap<>();
        int result = 0;

        for (int right = 0; right < arr.length; right++) {
            // Expand window: add arr[right]
            // Update windowState

            // Shrink window if condition violated
            while (windowNeedsShrinking()) {
                // Remove arr[left]
                // Update windowState
                left++;
            }

            // Update result
            result = updateResult(windowState);
        }

        return result;
    }

    // Example: Maximum sum subarray of size k
    public int maxSumSubarray(int[] arr, int k) {
        int windowSum = 0;
        int maxSum = Integer.MIN_VALUE;
        int left = 0;

        for (int right = 0; right < arr.length; right++) {
            windowSum += arr[right];

            if (right >= k - 1) {
                maxSum = Math.max(maxSum, windowSum);
                windowSum -= arr[left];
                left++;
            }
        }

        return maxSum;
    }

    // Example: Longest substring with at most K distinct characters
    public int longestSubstringKDistinct(String s, int k) {
        Map<Character, Integer> charCount = new HashMap<>();
        int maxLength = 0;
        int left = 0;

        for (int right = 0; right < s.length(); right++) {
            // Expand window
            char rightChar = s.charAt(right);
            charCount.put(rightChar, charCount.getOrDefault(rightChar, 0) + 1);

            // Shrink window if more than k distinct
            while (charCount.size() > k) {
                char leftChar = s.charAt(left);
                charCount.put(leftChar, charCount.get(leftChar) - 1);
                if (charCount.get(leftChar) == 0) {
                    charCount.remove(leftChar);
                }
                left++;
            }

            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

### Kotlin

```kotlin
// Generic template
fun slidingWindowTemplate(arr: IntArray, k: Int): Int {
    var left = 0
    val windowState = mutableMapOf<Int, Int>()
    var result = 0

    for (right in arr.indices) {
        // Expand window: add arr[right]
        // Update windowState

        // Shrink window if condition violated
        while (windowNeedsShrinking()) {
            // Remove arr[left]
            // Update windowState
            left++
        }

        // Update result
        result = updateResult(windowState)
    }

    return result
}

// Example: Maximum sum subarray of size k
fun maxSumSubarray(arr: IntArray, k: Int): Int {
    var windowSum = 0
    var maxSum = Int.MIN_VALUE
    var left = 0

    for (right in arr.indices) {
        windowSum += arr[right]

        if (right >= k - 1) {
            maxSum = maxOf(maxSum, windowSum)
            windowSum -= arr[left]
            left++
        }
    }

    return maxSum
}

// Example: Longest substring with at most K distinct characters
fun longestSubstringKDistinct(s: String, k: Int): Int {
    val charCount = mutableMapOf<Char, Int>()
    var maxLength = 0
    var left = 0

    for (right in s.indices) {
        // Expand window
        val rightChar = s[right]
        charCount[rightChar] = charCount.getOrDefault(rightChar, 0) + 1

        // Shrink window if more than k distinct
        while (charCount.size > k) {
            val leftChar = s[left]
            charCount[leftChar] = charCount[leftChar]!! - 1
            if (charCount[leftChar] == 0) {
                charCount.remove(leftChar)
            }
            left++
        }

        maxLength = maxOf(maxLength, right - left + 1)
    }

    return maxLength
}
```

## Common Variations

### 1. Fixed-Size Window
- Maximum/minimum sum of size k subarray
- Average of all subarrays of size k

### 2. Dynamic Window with Condition
- Longest substring with at most k distinct characters
- Minimum window substring containing all characters
- Longest substring without repeating characters

### 3. Window with Target
- Subarray with sum equals k
- Minimum size subarray with sum >= target

## Practice Problems

### Easy
1. Maximum Sum Subarray of Size K
2. Average of Subarrays of Size K
3. Maximum of All Subarrays of Size K

### Medium
4. Longest Substring with K Distinct Characters
5. Fruits into Baskets
6. Longest Substring Without Repeating Characters
7. Longest Repeating Character Replacement
8. Minimum Window Substring
9. Permutation in String
10. Find All Anagrams in a String

### Hard
11. Sliding Window Maximum
12. Minimum Window Subsequence
13. Substring with Concatenation of All Words

## Key Insights for Senior Engineers

1. **Optimization**: Sliding window optimizes from O(n²) or O(n³) to O(n)
2. **Trade-offs**: Uses O(k) extra space for tracking window state
3. **Edge Cases**:
   - Empty input
   - Window size larger than array
   - All elements same
4. **Variations**: Can be combined with other patterns (HashMap, Heap)
5. **Real-world**: Used in rate limiting, streaming data analysis, network packet analysis

## Common Mistakes

1. Not handling edge case where k > array length
2. Forgetting to update window state when shrinking
3. Off-by-one errors in window size calculation
4. Not considering when to expand vs shrink window
5. Incorrect initialization of result variable

## Complexity Analysis

| Operation | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Fixed Window | O(n) | O(1) |
| Dynamic Window | O(n) | O(k) where k is window size |
| With HashMap | O(n) | O(k) where k is unique elements |
