## 01. Largest in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/largest-element-in-array4009/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array arr[]. The task is to find the largest element and return it.Examples:Input: arr[] = [1, 8, 7, 56, 90]

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** There is only one element which is the largest.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 23:28:04
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def largest(self, arr: list[int]) -> int:
        largest = max(arr)
        return largest
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-31 23:27:48
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def largest(self, arr: list[int]) -> int:
        largest = max(arr)
        return largest
```

*Generated on: 12/31/2026, 11:28:44 PM*