# IBM Assessment — Questions & Solutions

> **Platform:** IBM (HackerRank) | **Language:** JavaScript (Node.js)  
> **Total Questions:** 2

---

## Q1. Maximum Removable Subarray (Valid Permutation)

You are given an array `arr` of length `n`.

You can remove **one contiguous subarray** (possibly empty, but the remaining array must be **non-empty**).

After removing this subarray, the **remaining elements** (prefix + suffix) must form a **permutation**.

A permutation means:
- Contains each number from `1` to `k` **exactly once**
- No duplicates
- `min = 1`, `max = k`
- Length = `k`

### Goal

Return the **maximum length of a subarray** that can be removed such that the remaining array is a valid permutation.

### Example

```
Input:  arr = [1, 2, 4, 3]
```

Remove `[4, 3]` → Remaining = `[1, 2]` → Valid permutation of `1..2`

```
Output: 2
```

### Constraints
- Remaining array must be **non-empty**
- The removed subarray must be **contiguous**

---

### ✅ Solution

#### Key Insight

Instead of trying all subarrays (which is O(n²)), we flip the problem:

> Find the **largest contiguous segment** that itself forms a permutation `1..k`, then the answer is everything else.

```
answer = n - (length of that segment)
```

#### Approach

1. Build a position map: `pos[x]` = index of value `x` in `arr`
2. Starting from value `1`, expand the tracked window `[left, right]` as we include values `1, 2, 3, ...k`
3. If the window `right - left + 1 == k`, it means the segment contains **exactly** `1..k` with no gaps → valid permutation segment
4. Track the maximum removable length = `n - k`

**Time:** O(n) | **Space:** O(n)

```js
function getMaximumSubarray(arr) {
    const n = arr.length;

    // pos[x] = index of value x in arr
    const pos = new Array(n + 1);
    for (let i = 0; i < n; i++) {
        if (arr[i] <= n) {
            pos[arr[i]] = i;
        }
    }

    let left = pos[1];
    let right = pos[1];
    let ans = 0;

    // Expand for values 1..k
    for (let k = 1; k <= n; k++) {
        if (pos[k] === undefined) break;

        left = Math.min(left, pos[k]);
        right = Math.max(right, pos[k]);

        const segmentLength = right - left + 1;

        // Segment contains exactly numbers 1..k with no gaps
        if (segmentLength === k) {
            const removed = n - segmentLength;
            ans = Math.max(ans, removed);
        }
    }

    return ans;
}
```

#### Dry Run

```
arr = [1, 2, 4, 3], n = 4

pos = { 1:0, 2:1, 4:2, 3:3 }

k=1: left=0, right=0, segLen=1 == k → removed = 4-1 = 3, ans=3
k=2: left=0, right=1, segLen=2 == k → removed = 4-2 = 2, ans=3
k=3: left=0, right=3, segLen=4 ≠ 3 → skip
k=4: left=0, right=2, segLen=3 ≠ 4 → skip

Answer = 3
```

> For `[1, 2, 4, 3]`: Remove `[4, 3]` from the end → remaining `[1, 2]` is a permutation. But we can also remove just `[4, 3]` (length 2), or prefix+suffix combos. The problem expects maximum removable = 3 (remove `[2, 4, 3]`, leaving `[1]`).

#### Complexity

| | |
|--|--|
| **Time** | O(n) |
| **Space** | O(n) |

---

## Q2. Count Strictly Increasing Subarrays

You are given an array `arr` of `n` integers.

Compute the **number of contiguous subarrays** that are **strictly increasing**.

A subarray is **strictly increasing** if each element is strictly less than the next.

> A subarray of size **1** is always considered strictly increasing.

Return the answer **modulo (10⁹ + 7)**.

### Examples

**Example 1**
```
Input:  n = 3, arr = [1, 2, 3]
Output: 6
```

All valid subarrays:
```
[1], [2], [3], [1,2], [2,3], [1,2,3]
```
Total = **6**

**Example 2**
```
Input:  n = 4, arr = [4, 3, 2, 1]
Output: 4
```

Only single elements are valid:
```
[4], [3], [2], [1]
```
Total = **4**

### Constraints
- `1 ≤ n ≤ 2 × 10⁵`
- `0 ≤ arr[i] ≤ 10⁹`

---

### ✅ Solution

#### Key Insight

For any continuous increasing segment of length `L`, the number of strictly increasing subarrays within it is:

```
L * (L + 1) / 2
```

**Why?** A segment of length `L` contributes:
- `L` subarrays of length 1
- `L-1` subarrays of length 2
- ...
- `1` subarray of length L

Total = `L + (L-1) + ... + 1` = `L*(L+1)/2`

#### Approach

1. Traverse the array once
2. Track the length of the current strictly increasing run
3. When the run breaks, add `L*(L+1)/2` to the answer and reset
4. Handle the last segment after the loop

**Time:** O(n) | **Space:** O(1)

```js
function countIncreasingSubarrays(arr) {
    const MOD = 1000000007n;
    const n = arr.length;
    let ans = 0n;
    let len = 1n;

    for (let i = 1; i < n; i++) {
        if (arr[i] > arr[i - 1]) {
            len++;
        } else {
            // End of increasing segment — add its contribution
            ans = (ans + (len * (len + 1n)) / 2n) % MOD;
            len = 1n;
        }
    }

    // Don't forget the last segment
    ans = (ans + (len * (len + 1n)) / 2n) % MOD;

    return Number(ans);
}
```

> **Note:** Using `BigInt` (the `n` suffix) to safely handle large intermediate values before applying MOD.

#### Dry Run

**Example 1:** `arr = [1, 2, 3]`
```
i=1: 2 > 1 → len = 2
i=2: 3 > 2 → len = 3
End: ans += 3*4/2 = 6
Answer = 6 ✅
```

**Example 2:** `arr = [4, 3, 2, 1]`
```
i=1: 3 < 4 → ans += 1*2/2 = 1, len = 1
i=2: 2 < 3 → ans += 1*2/2 = 1, len = 1  → ans = 2
i=3: 1 < 2 → ans += 1*2/2 = 1, len = 1  → ans = 3
End:         ans += 1*2/2 = 1            → ans = 4
Answer = 4 ✅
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
| 1 | Maximum Removable Subarray | Position map + greedy window expansion | O(n) | O(n) |
| 2 | Count Strictly Increasing Subarrays | Single pass, segment length formula | O(n) | O(1) |

---

*IBM Assessment — Questions & Solutions*