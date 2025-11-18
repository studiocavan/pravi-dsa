# Two Pointers Pattern

## When to Use

Use the two pointers pattern when you need to **search for pairs** in a sorted array or **partition** an array/string.

### Key Indicators:
- Sorted array or can be sorted
- Looking for pairs, triplets with a target sum
- Partitioning elements (move all X to one side)
- Comparing elements from both ends
- Keywords: "pair", "triplet", "sorted", "partition"

## Pattern Types

### 1. Opposite Direction (Left & Right)
Pointers start at both ends and move toward each other.

### 2. Same Direction (Fast & Slow)
Both pointers move in the same direction at different speeds.

## Core Concept

Instead of nested loops (O(n²)), use two pointers to reduce to O(n):
- Start at different positions
- Move based on comparison logic
- Avoid redundant comparisons

**Time Complexity**: O(n) or O(n log n) with sorting
**Space Complexity**: O(1) - no extra space needed

## Template Code

### Python

```python
# Template 1: Opposite Direction (Left & Right)
def two_pointers_opposite(arr):
    """
    Pointers start at both ends, move toward center
    """
    left = 0
    right = len(arr) - 1

    while left < right:
        # Process arr[left] and arr[right]

        if condition_met:
            # Process or store result
            left += 1
            right -= 1
        elif need_larger_value:
            left += 1
        else:
            right -= 1

    return result


# Template 2: Same Direction (Fast & Slow)
def two_pointers_same_direction(arr):
    """
    Both pointers move in same direction at different speeds
    """
    slow = 0

    for fast in range(len(arr)):
        if condition_met:
            # Process arr[slow] and arr[fast]
            slow += 1

    return slow  # Or other result


# Example 1: Two Sum in Sorted Array
def two_sum_sorted(arr, target):
    """
    Find two numbers that sum to target in sorted array
    """
    left = 0
    right = len(arr) - 1

    while left < right:
        current_sum = arr[left] + arr[right]

        if current_sum == target:
            return [left, right]
        elif current_sum < target:
            left += 1
        else:
            right -= 1

    return [-1, -1]


# Example 2: Remove Duplicates from Sorted Array (in-place)
def remove_duplicates(arr):
    """
    Remove duplicates in-place, return new length
    """
    if not arr:
        return 0

    slow = 0  # Position of last unique element

    for fast in range(1, len(arr)):
        if arr[fast] != arr[slow]:
            slow += 1
            arr[slow] = arr[fast]

    return slow + 1


# Example 3: Three Sum
def three_sum(nums):
    """
    Find all unique triplets that sum to zero
    """
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        # Skip duplicates for first element
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # Two pointers for remaining elements
        left = i + 1
        right = len(nums) - 1
        target = -nums[i]

        while left < right:
            current_sum = nums[left] + nums[right]

            if current_sum == target:
                result.append([nums[i], nums[left], nums[right]])

                # Skip duplicates
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1

                left += 1
                right -= 1
            elif current_sum < target:
                left += 1
            else:
                right -= 1

    return result


# Example 4: Container With Most Water
def max_area(height):
    """
    Find two lines that form container with most water
    """
    left = 0
    right = len(height) - 1
    max_area = 0

    while left < right:
        # Calculate area
        width = right - left
        current_area = min(height[left], height[right]) * width
        max_area = max(max_area, current_area)

        # Move pointer with smaller height
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return max_area
```

### Java

```java
public class TwoPointers {

    // Template 1: Opposite Direction
    public int[] twoPointersOpposite(int[] arr) {
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            // Process arr[left] and arr[right]

            if (conditionMet()) {
                left++;
                right--;
            } else if (needLargerValue()) {
                left++;
            } else {
                right--;
            }
        }

        return result;
    }

    // Template 2: Same Direction
    public int twoPointersSameDirection(int[] arr) {
        int slow = 0;

        for (int fast = 0; fast < arr.length; fast++) {
            if (conditionMet()) {
                // Process arr[slow] and arr[fast]
                slow++;
            }
        }

        return slow;
    }

    // Example 1: Two Sum in Sorted Array
    public int[] twoSumSorted(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            int currentSum = arr[left] + arr[right];

            if (currentSum == target) {
                return new int[]{left, right};
            } else if (currentSum < target) {
                left++;
            } else {
                right--;
            }
        }

        return new int[]{-1, -1};
    }

    // Example 2: Remove Duplicates
    public int removeDuplicates(int[] arr) {
        if (arr.length == 0) return 0;

        int slow = 0;

        for (int fast = 1; fast < arr.length; fast++) {
            if (arr[fast] != arr[slow]) {
                slow++;
                arr[slow] = arr[fast];
            }
        }

        return slow + 1;
    }

    // Example 3: Three Sum
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();

        for (int i = 0; i < nums.length - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue;

            int left = i + 1;
            int right = nums.length - 1;
            int target = -nums[i];

            while (left < right) {
                int currentSum = nums[left] + nums[right];

                if (currentSum == target) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));

                    while (left < right && nums[left] == nums[left + 1]) left++;
                    while (left < right && nums[right] == nums[right - 1]) right--;

                    left++;
                    right--;
                } else if (currentSum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }

        return result;
    }

    // Example 4: Container With Most Water
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int maxArea = 0;

        while (left < right) {
            int width = right - left;
            int currentArea = Math.min(height[left], height[right]) * width;
            maxArea = Math.max(maxArea, currentArea);

            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }

        return maxArea;
    }
}
```

### Kotlin

```kotlin
// Template 1: Opposite Direction
fun twoPointersOpposite(arr: IntArray): IntArray {
    var left = 0
    var right = arr.size - 1

    while (left < right) {
        // Process arr[left] and arr[right]

        when {
            conditionMet() -> {
                left++
                right--
            }
            needLargerValue() -> left++
            else -> right--
        }
    }

    return result
}

// Template 2: Same Direction
fun twoPointersSameDirection(arr: IntArray): Int {
    var slow = 0

    for (fast in arr.indices) {
        if (conditionMet()) {
            // Process arr[slow] and arr[fast]
            slow++
        }
    }

    return slow
}

// Example 1: Two Sum in Sorted Array
fun twoSumSorted(arr: IntArray, target: Int): IntArray {
    var left = 0
    var right = arr.size - 1

    while (left < right) {
        val currentSum = arr[left] + arr[right]

        when {
            currentSum == target -> return intArrayOf(left, right)
            currentSum < target -> left++
            else -> right--
        }
    }

    return intArrayOf(-1, -1)
}

// Example 2: Remove Duplicates
fun removeDuplicates(arr: IntArray): Int {
    if (arr.isEmpty()) return 0

    var slow = 0

    for (fast in 1 until arr.size) {
        if (arr[fast] != arr[slow]) {
            slow++
            arr[slow] = arr[fast]
        }
    }

    return slow + 1
}

// Example 3: Three Sum
fun threeSum(nums: IntArray): List<List<Int>> {
    nums.sort()
    val result = mutableListOf<List<Int>>()

    for (i in 0 until nums.size - 2) {
        if (i > 0 && nums[i] == nums[i - 1]) continue

        var left = i + 1
        var right = nums.size - 1
        val target = -nums[i]

        while (left < right) {
            val currentSum = nums[left] + nums[right]

            when {
                currentSum == target -> {
                    result.add(listOf(nums[i], nums[left], nums[right]))

                    while (left < right && nums[left] == nums[left + 1]) left++
                    while (left < right && nums[right] == nums[right - 1]) right--

                    left++
                    right--
                }
                currentSum < target -> left++
                else -> right--
            }
        }
    }

    return result
}

// Example 4: Container With Most Water
fun maxArea(height: IntArray): Int {
    var left = 0
    var right = height.size - 1
    var maxArea = 0

    while (left < right) {
        val width = right - left
        val currentArea = minOf(height[left], height[right]) * width
        maxArea = maxOf(maxArea, currentArea)

        if (height[left] < height[right]) {
            left++
        } else {
            right--
        }
    }

    return maxArea
}
```

## Common Variations

### 1. Opposite Direction
- Two Sum in sorted array
- Valid Palindrome
- Container with Most Water
- Trapping Rain Water

### 2. Same Direction (Fast & Slow)
- Remove duplicates from sorted array
- Move zeros to end
- Remove element
- Segregate even/odd numbers

### 3. Multiple Pointers
- Three Sum (1 fixed + 2 pointers)
- Four Sum (2 fixed + 2 pointers)

## Practice Problems

### Easy
1. Two Sum II (Sorted Array)
2. Valid Palindrome
3. Remove Duplicates from Sorted Array
4. Move Zeroes
5. Remove Element

### Medium
6. Three Sum
7. Three Sum Closest
8. Container With Most Water
9. Sort Colors (Dutch National Flag)
10. Squares of a Sorted Array
11. Partition Labels

### Hard
12. Trapping Rain Water
13. Four Sum
14. Substring with Concatenation of All Words

## Key Insights for Senior Engineers

1. **Optimization**: Reduces O(n²) nested loops to O(n)
2. **In-place**: Often used for in-place array modifications (O(1) space)
3. **Sorting Trade-off**: May require O(n log n) sorting first
4. **Greedy Choice**: Choosing which pointer to move is often a greedy decision
5. **Proof of Correctness**: Should be able to prove why moving pointers doesn't miss solutions

## Common Mistakes

1. Not considering when array needs to be sorted first
2. Off-by-one errors in pointer initialization
3. Infinite loops when pointers don't converge
4. Not handling duplicates correctly (especially in Three Sum)
5. Modifying array while using two pointers without tracking changes

## Complexity Analysis

| Operation | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Opposite Direction | O(n) | O(1) |
| Same Direction | O(n) | O(1) |
| With Sorting | O(n log n) | O(1) or O(n) depending on sort |
| Three Sum | O(n²) | O(1) excluding output |
| Four Sum | O(n³) | O(1) excluding output |

## Real-World Applications

- Memory management (compaction, garbage collection)
- String processing and validation
- Array partitioning in quicksort
- Network packet processing
- Data deduplication
