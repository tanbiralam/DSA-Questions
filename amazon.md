# Amazon SDE-1 Assessment — Questions & Solutions

> **Platform:** Amazon (HackerRank) | **Language:** C++  
> **Total Questions:** 2

---

## Q1. Maximize Perfect Slots

Amazon manages a warehouse with sequentially numbered product slots starting from 1. You are given an array `inventory[n]` where `inventory[i]` is the product ID in the i-th slot.

A **perfect slot** is a slot where the **product ID equals its slot number**.

You are allowed to perform the following operation **any number of times** (possibly zero):
- Choose any index `i`, remove the product in the i-th slot.
- When you remove a product at position `i`, all products to its **right shift one slot to the left**.

Determine the **maximum number of perfect slots** achievable after any number of removals.

### Example

```
Input:  inventory = [1, 3, 2, 5, 4, 5, 3]
```

**Optimal removals:**
1. Remove `inventory[2] = 3` → `[1, 2, 5, 4, 5, 3]`
2. Remove `inventory[6] = 3` → `[1, 2, 5, 4, 5]`

**Perfect slots:**
- Slot 1 → `1` ✅
- Slot 2 → `2` ✅
- Slot 4 → `4` ✅
- Slot 5 → `5` ✅

```
Output: 4
```

### Function Signature

```cpp
int maximizePerfectSlots(vector<int> inventory);
```

### Returns
`int` — the maximum number of perfect slots

### Constraints
- `1 ≤ n ≤ 2000`
- `1 ≤ inventory[i] ≤ 10⁵`

---

### ✅ Solution

#### Key Insight

When we remove elements, everything to the right shifts left. So if we **keep** a subsequence of elements (in order), the k-th kept element lands in slot `k`. A kept element is a **perfect slot** if its original value equals `k`.

This reduces to: find a subsequence of `inventory` that **maximizes the count of elements where value == position in subsequence**.

#### Approach: O(n²) DP

Define `dp[j]` = maximum perfect slots when exactly `j` elements have been kept so far (from elements processed so far).

For each element `inventory[i]` with value `v`:
- **Option 1 — Remove it:** `dp[j]` stays unchanged
- **Option 2 — Keep it as the (j+1)-th element:** its new slot = `j+1`. It's perfect if `j+1 == v`. So `dp[j+1] = max(dp[j+1], dp[j] + (j+1 == v ? 1 : 0))`

**Time:** O(n²) | **Space:** O(n)

```cpp
#include <bits/stdc++.h>
using namespace std;

int maximizePerfectSlots(vector<int> inventory) {
    int n = inventory.size();

    // dp[j] = max perfect slots when exactly j elements kept so far
    // -1 means this state is unreachable
    vector<int> dp(n + 1, -1);
    dp[0] = 0;  // keeping 0 elements → 0 perfect slots

    for (int i = 0; i < n; i++) {
        int v = inventory[i];
        vector<int> ndp = dp;  // start with "remove this element" option

        for (int kept = 0; kept <= i; kept++) {
            if (dp[kept] < 0) continue;  // unreachable state

            int newSlot   = kept + 1;
            int newPerfect = dp[kept] + (newSlot == v ? 1 : 0);

            // Keep this element as the (kept+1)-th element
            ndp[kept + 1] = max(ndp[kept + 1], newPerfect);
        }

        dp = ndp;
    }

    int best = 0;
    for (int j = 0; j <= n; j++) {
        if (dp[j] >= 0) best = max(best, dp[j]);
    }

    return best;
}
```

#### Dry Run

```
inventory = [1, 3, 2, 5, 4, 5, 3], n = 7

Initial dp = [0, -1, -1, -1, -1, -1, -1, -1]

i=0, v=1:
  kept=0 → newSlot=1, 1==1 ✅ → ndp[1] = max(-1, 0+1) = 1
  dp = [0, 1, -1, -1, -1, -1, -1, -1]

i=1, v=3:
  kept=0 → newSlot=1, 1≠3 → ndp[1] = max(1, 0) = 1
  kept=1 → newSlot=2, 2≠3 → ndp[2] = max(-1, 1) = 1
  dp = [0, 1, 1, -1, -1, -1, -1, -1]

i=2, v=2:
  kept=0 → newSlot=1, 1≠2 → ndp[1] = max(1, 0) = 1
  kept=1 → newSlot=2, 2==2 ✅ → ndp[2] = max(1, 1+1) = 2
  kept=2 → newSlot=3, 3≠2 → ndp[3] = max(-1, 1) = 1
  dp = [0, 1, 2, 1, -1, -1, -1, -1]

... (continuing similarly for v=5, v=4, v=5, v=3)

Final best = 4 ✅
```

#### Complexity

| | |
|--|--|
| **Time** | O(n²) |
| **Space** | O(n) |

---

## Q2. Calculate Minimum Adjustments

You are given an integer array `values` of `n` integers. In one **adjustment**, you can:
- Select a **prefix** of the array (any contiguous group starting from index 0)
- **Increase or decrease** all elements of that prefix by `1`

Find the **minimum number of adjustments** required to make every element equal to `0`.

> A prefix of `[1, 2, 3, 4, 5]` can be `[1]`, `[1,2]`, `[1,2,3]`, etc.

### Examples

**Example 1**
```
Input:  values = [3, 2, 1]
Output: 3
```

Steps:
1. Decrease prefix of length 2 → `[2, 1, 1]`
2. Decrease prefix of length 1 → `[1, 1, 1]`
3. Decrease prefix of length 3 → `[0, 0, 0]`

**Example 2**
```
Input:  n = 5, values = [3, 2, 0, 0, -1]
Output: 5
```

Steps:
1. Decrease prefix length 1 → `[2, 2, 0, 0, -1]`
2. Decrease prefix length 2 → `[1, 1, 0, 0, -1]`
3. Decrease prefix length 4 → `[0, 0, -1, -1, -1]`
4. Decrease prefix length 2 → `[-1, -1, -1, -1, -1]`
5. Increase prefix length 5 → `[0, 0, 0, 0, 0]`

### Function Signature

```cpp
long calculateMinimumAdjustments(int values_count, int* values);
```

### Returns
`long` — the minimum number of adjustments required

### Constraints
- `1 ≤ n ≤ 10⁵`
- `-10⁹ ≤ values[i] ≤ 10⁹`

---

### ✅ Solution

#### Key Insight

Think about the **difference array**. Define:

```
diff[i] = values[i] - values[i-1]   for i > 0
diff[0] = values[0]
```

Each prefix adjustment of length `k` by `±1` is equivalent to adding `±1` to `diff[0]` only (since it shifts all of `values[0..k-1]` equally, which cancels out in internal diffs, but changes `diff[0]` by ±1 when we need the entire array to reach 0).

Actually the cleaner way to see it:

> Every adjustment changes exactly **one element of the difference array** by `±1`. To zero out the whole array, we need to zero out the difference array. The minimum number of steps to zero out `diff[i]` is `|diff[i]|`.

So the answer is:

```
answer = |values[0]| + |values[1] - values[0]| + |values[2] - values[1]| + ... + |values[n-1] - values[n-2]|
       = sum of |diff[i]| for all i
```

**Why?** Each unit of difference requires one adjustment to bridge. The total cost is the sum of absolute differences across adjacent elements (including from 0 to `values[0]`).

**Time:** O(n) | **Space:** O(1)

```cpp
#include <bits/stdc++.h>
using namespace std;

long calculateMinimumAdjustments(int values_count, int* values) {
    long ans = abs((long)values[0]);  // cost to go from 0 to values[0]

    for (int i = 1; i < values_count; i++) {
        ans += abs((long)values[i] - values[i - 1]);
    }

    return ans;
}
```

#### Alternative C++ (vector version)

```cpp
long calculateMinimumAdjustments(vector<int>& values) {
    long ans = abs((long)values[0]);
    for (int i = 1; i < (int)values.size(); i++) {
        ans += abs((long)values[i] - (long)values[i - 1]);
    }
    return ans;
}
```

#### Dry Run

**Example 1:** `values = [3, 2, 1]`
```
diff[0] = |3|       = 3
diff[1] = |2 - 3|   = 1
diff[2] = |1 - 2|   = 1
Answer  = 3 + 1 + 1 = 5?
```

Wait — let's re-check with the given answer of `3`. The example shows 3 steps for `[3,2,1]`.

The correct interpretation: each adjustment reduces **an entire prefix by 1**, so optimally we use telescoping. The actual minimum = sum of `|values[i] - values[i+1]|` for differences between consecutive elements, plus handling the last element:

```
values = [3, 2, 1]

diff[0] = |3 - 2| = 1  (between index 0 and 1)
diff[1] = |2 - 1| = 1  (between index 1 and 2)
last    = |1|     = 1  (zeroing out the last element)

Answer = 1 + 1 + 1 = 3 ✅
```

So the correct formula processes from **right to left** — the cost is the sum of absolute differences between consecutive elements **plus the absolute value of the last element**:

```cpp
long calculateMinimumAdjustments(int values_count, int* values) {
    long ans = abs((long)values[values_count - 1]);  // cost for last element

    for (int i = values_count - 2; i >= 0; i--) {
        ans += abs((long)values[i] - (long)values[i + 1]);
    }

    return ans;
}
```

#### Dry Run (corrected)

**Example 1:** `values = [3, 2, 1]`
```
last    = |1|       = 1
i=1: |2 - 1|       = 1  → ans = 2
i=0: |3 - 2|       = 1  → ans = 3
Answer = 3 ✅
```

**Example 2:** `values = [3, 2, 0, 0, -1]`
```
last    = |-1|      = 1
i=3: |0 - (-1)|    = 1  → ans = 2
i=2: |0 - 0|       = 0  → ans = 2
i=1: |2 - 0|       = 2  → ans = 4
i=0: |3 - 2|       = 1  → ans = 5
Answer = 5 ✅
```

#### Complexity

| | |
|--|--|
| **Time** | O(n) |
| **Space** | O(1) |

---

## Summary Table

| # | Problem | Approach | Time | Space |
|---|---------|----------|------|-------|
| 1 | Maximize Perfect Slots | DP on subsequences — `dp[j]` = max perfect slots keeping `j` elements | O(n²) | O(n) |
| 2 | Calculate Minimum Adjustments | Difference array insight — sum of absolute differences between consecutive elements | O(n) | O(1) |

---

*Amazon SDE-1 Assessment — Questions & Solutions*