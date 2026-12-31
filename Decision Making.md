## 01. Decision Making

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/decision-making/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given two integers, n and m, check the relation between them. Print "less" if n < m, "equal" if n = = m, and "greater" if n > m. Print the result followed by a newline.Examples : Input: n = 4, m = 8

#### Examples

##### Example 1

- **Output:**
```text
greater
```
- **Explanation:** 8 > 4 so print 'greater'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 21:07:10
- **Status:** Correct
- **Marks:** 0

```python
n = int(input())
m = int(input())

if n < m:
    print("less")

elif n == m:
    print("equal")

else:
    print("greater")
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-31 21:06:36
- **Status:** Correct
- **Marks:** 1

```python
n = int(input())
m = int(input())

if n < m:
    print("less")

elif n == m:
    print("equal")

else:
    print("greater")
```

*Generated on: 12/31/2026, 9:09:00 PM*