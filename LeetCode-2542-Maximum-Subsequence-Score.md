# LeetCode 2542 – Maximum Subsequence Score

**Difficulty:** Medium  
**Topics:** Array, Sorting, Greedy, Heap, PriorityQueue

## Problem
Given two integer arrays `nums1` and `nums2` of equal length and an integer `k`, select exactly `k` indices.

The score is calculated as:

`Score = Sum of selected nums1 elements × Minimum of selected nums2 elements`

Return the maximum possible score.

## Java Solution

```java
import java.util.*;

class Solution {
    public long maxScore(int[] nums1, int[] nums2, int k) {
        int n = nums1.length;
        int[][] arr = new int[n][2];

        for (int i = 0; i < n; i++) {
            arr[i][0] = nums2[i];
            arr[i][1] = nums1[i];
        }

        Arrays.sort(arr, (a, b) -> Integer.compare(b[0], a[0]));

        PriorityQueue<Integer> pq = new PriorityQueue<>();
        long sum = 0;
        long ans = 0;

        for (int[] pair : arr) {
            pq.add(pair[1]);
            sum += pair[1];

            if (pq.size() > k) {
                sum -= pq.poll();
            }

            if (pq.size() == k) {
                ans = Math.max(ans, sum * pair[0]);
            }
        }

        return ans;
    }
}
```

## Example

**Input:**
```text
nums1 = [1, 3, 3, 2]
nums2 = [2, 1, 3, 4]
k = 3
```

**Output:**
```text
12
```

**Explanation:**

Selected `nums1` elements = `[1, 3, 2]`

Sum = `1 + 3 + 2 = 6`

Minimum `nums2` = `2`

Score = `6 × 2 = 12`

## Complexity Analysis

- Time Complexity: `O(n log n + n log k)`
- Space Complexity: `O(n + k)`

## Concepts Learned

1. Sorting in descending order
2. Greedy algorithm
3. Min heap using `PriorityQueue`
4. Pairing elements from two arrays
5. Maximum score optimization

**Key Learning:** Sorting by `nums2` in descending order and using a min heap lets us maintain the maximum sum of `k` selected `nums1` values for each candidate minimum `nums2` value.
