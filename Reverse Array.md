## 01. Reverse Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-an-array/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array of integers arr[], reverse the array in place.Examples:Input: arr = [1, 4, 3, 2, 6, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]Explanation: The array has only single element, hence the reversed array is same as the original.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 13:41:06
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def reverseArray(self, arr: list[int]) -> None:
        # code here
       arr[:] = arr[::-1]
```

#### Solution 2 (Python)

- **Submitted:** 2027-01-01 13:41:01
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def reverseArray(self, arr: list[int]) -> None:
        # code here
       arr[:] = arr[::-1]
```

*Generated on: 1/1/2027, 1:42:36 PM*