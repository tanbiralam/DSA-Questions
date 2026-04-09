# Nebius Early Assessment — Questions & Solutions

> **Platform:** Nebius | **Language:** C++23  
> **Total Questions:** 4

---

## Q1. Complementary Pairs

Two strings form a **complementary pair** if there exists some permutation of their concatenation that forms a palindrome.

> **Key Insight:** A string can be rearranged into a palindrome if and only if **at most one character has an odd frequency**. So for two strings to be complementary, their combined character frequency mask must have at most 1 bit set (i.e., at most one character appears an odd number of times overall).

Given an array of strings, find the **number of complementary pairs** that can be formed.  
Note that pairs `(i, j)` and (j, i)` are considered the same.

### Example

```
stringData = ["abc", "abcd", "bc", "adc"]
```

The complementary pairs are:
- `("abc", "abcd")` → concatenated to `"abcabcd"`, arrangeable as `"abcdcba"`
- `("abc", "bc")` → concatenated to `"abcbc"`, arrangeable as `"bcacb"`
- `("abcd", "adc")` → concatenated to `"abcdadc"`, arrangeable as `"acddbca"`

**Answer: 3**

### Function Signature

```cpp
long countComplementaryPairs(vector<string> stringData);
```

### Returns
`long` — the number of complementary pairs that can be formed

### Constraints
- `1 ≤ n ≤ 10⁵`
- `1 ≤ length(stringData[i]) ≤ 3 × 10⁵`
- `1 ≤ sum of lengths of all strings ≤ 3 × 10⁵`
- All strings consist of **lowercase English letters** only

---

### ✅ Solution

#### Approach: Bitmask + HashMap

Each string is represented as a **26-bit integer mask** where bit `i` is set if character `'a' + i` appears an **odd** number of times.

Two strings form a complementary pair if their combined mask has **at most 1 bit set**, meaning:
- `mask_a XOR mask_b == 0` (all characters cancel out — even total frequencies)
- `mask_a XOR mask_b == (1 << i)` for some `i` (exactly one character has an odd total)

**Steps:**
1. Compute the bitmask for each string.
2. Use a frequency map to count how many strings have each mask.
3. For each string's mask, count valid partners:
   - Check the map for `mask XOR 0` (exact complement)
   - Check the map for `mask XOR (1 << i)` for each of 26 characters

**Time Complexity:** O(N × 26) where N = total string length  
**Space Complexity:** O(n)

```cpp
#include <bits/stdc++.h>
using namespace std;

long countComplementaryPairs(vector<string> stringData) {
    unordered_map<int, long> freq;

    // Step 1: Build bitmask for each string and count frequencies
    for (auto& s : stringData) {
        int mask = 0;
        for (char c : s)
            mask ^= 1 << (c - 'a');
        freq[mask]++;
    }

    long ans = 0;

    // Step 2: For each unique mask, find valid pair partners
    for (auto& [mask, cnt] : freq) {
        // Case 1: Both strings have same mask → XOR = 0 (all even)
        // C(cnt, 2) pairs within this group
        ans += cnt * (cnt - 1) / 2;

        // Case 2: XOR of two masks = exactly one bit set
        for (int i = 0; i < 26; i++) {
            int other = mask ^ (1 << i);
            // Only count other > mask to avoid double counting
            if (other > mask && freq.count(other))
                ans += cnt * freq[other];
        }
    }

    return ans;
}
```

#### Dry Run (Example)
```
"abc"  → mask = 111b  (a, b, c all odd)
"abcd" → mask = 1111b (a, b, c, d all odd)
"bc"   → mask = 110b  (b, c all odd)
"adc"  → mask = 1101b (a, d, c all odd)

"abc"  XOR "abcd" = 0001b → 1 bit set ✅
"abc"  XOR "bc"   = 0001b → 1 bit set ✅
"abcd" XOR "adc"  = 0010b → 1 bit set ✅
Answer = 3
```

---

## Q2. Pipeline Stability Streak

You are part of a development team managing **m microservices**. Every day, the system reports whether each service **passed (Y)** or **failed (N)** its health checks.

Find the **longest streak of consecutive days** during which **all services** passed their checks.

### Examples

**Example 1**
```
Input:  m = 3, n = 5
        data = ["YYY", "YYY", "YNN", "YYN", "YYN"]
Output: 2
```
- Days 1 & 2: All microservices passed ✅
- Day 3 onwards: At least one failed ❌

**Example 2**
```
Input:  m = 2, n = 2
        data = ["YN", "NN"]
Output: 0
```

### Function Signature

```cpp
int findMaximumStreak(int m, vector<string> data);
```

### Returns
`INTEGER` — the length of the longest streak of all-passing days

### Constraints
- `1 ≤ m ≤ 10`
- `1 ≤ n ≤ 10⁵`
- Each `data[i][j]` is either `'Y'` or `'N'`

---

### ✅ Solution

#### Approach: Linear Scan with Running Counter

For each day, check if all `m` characters in the string are `'Y'`. If yes, increment a running counter. If not, reset it to 0. Track the maximum value seen.

**Time Complexity:** O(n × m)  
**Space Complexity:** O(1)

```cpp
#include <bits/stdc++.h>
using namespace std;

int findMaximumStreak(int m, vector<string> data) {
    int best = 0, run = 0;

    for (auto& day : data) {
        // All services passed if string length == m and no 'N' found
        if ((int)day.size() == m && day.find('N') == string::npos)
            run++;
        else
            run = 0;

        if (run > best) best = run;
    }

    return best;
}
```

#### Dry Run (Example 1)
```
day = "YYY" → no 'N' → run = 1, best = 1
day = "YYY" → no 'N' → run = 2, best = 2
day = "YNN" → has 'N' → run = 0
day = "YYN" → has 'N' → run = 0
day = "YYN" → has 'N' → run = 0
Answer = 2 ✅
```

---

## Q3. Shortest Substring Containing Characters

You are given a string **s** containing lowercase letters (`a–z`).

Find the **length of the shortest substring** that contains **every distinct character** that appears in `s` at least once.

### Examples

**Example 1**
```
Input:  s = "dabbcabcd"
Output: 4
```
- All characters: `{a, b, c, d}`
- Shortest window: `"abcd"` → length **4**

**Example 2**
```
Input:  s = "asdfkjeghfalawefhaef"
Output: 13
```
- All characters: `{a, d, e, f, g, h, j, k, i, s, w}`
- Shortest window: `"sdfkjeghfalaw"` → length **13**

### Function Signature

```cpp
int shortestSubstring(string s);
```

### Returns
`INTEGER` — the length of the shortest substring containing all distinct characters

### Constraints
- `1 ≤ size of s ≤ 10⁵`
- `s` contains letters in the range `ascii[a–z]`

---

### ✅ Solution

#### Approach: Sliding Window (Two Pointer)

1. Count all **distinct characters** in `s` → this is `need`.
2. Use a sliding window with pointers `l` and `r`.
3. Expand `r` to include more characters; when the window contains all `need` characters (`have == need`), try shrinking from `l` to minimize length.
4. Track the minimum valid window length.

**Time Complexity:** O(n)  
**Space Complexity:** O(1) — only 26 characters

```cpp
#include <bits/stdc++.h>
using namespace std;

int shortestSubstring(string s) {
    int freq[26] = {}, window[26] = {};

    // Step 1: Count distinct characters needed
    for (char c : s) freq[c - 'a'] = 1;

    int need = 0;
    for (int x : freq) need += x;

    int l = 0, have = 0;
    int best = s.size();  // worst case = entire string

    // Step 2: Expand r, shrink l
    for (int r = 0; r < (int)s.size(); r++) {
        if (++window[s[r] - 'a'] == 1) have++;  // new distinct char covered

        // Step 3: Shrink from left while window is valid
        while (have == need) {
            best = min(best, r - l + 1);
            if (--window[s[l++] - 'a'] == 0) have--;  // lost a distinct char
        }
    }

    return best;
}
```

#### Dry Run (Example 1)
```
s = "dabbcabcd"
Distinct chars needed = {a, b, c, d} → need = 4

Expand r until window has all 4 chars:
  r=0: window={d:1}         have=1
  r=1: window={d:1,a:1}     have=2
  r=2: window={d:1,a:1,b:1} have=3
  r=3: window={...,b:2}     have=3
  r=4: window={...,c:1}     have=4 ✅ → window="dabbc" len=5, shrink l
    l=0 (d→0): have=3, stop
  r=5: window={a:2,...}     have=4 ✅ → window="abbca" len=5, shrink
    l=1 (a→1): still have=4 → window="bbca" len=4, shrink
    l=2 (b→1): still have=4 → window="bca" len=3... wait, d missing → have=3, stop
  ...
  Eventually best = 4 ("abcd")
Answer = 4 ✅
```

---

## Q4. Smart Sale

A sales executive has a bag of items, each assigned a specific **ID number**. Items with the **same ID** are easier to sell together. The executive can remove **up to m items** from the bag.

Determine the **minimum number of different IDs** the bag will contain after removing the allowed number of items.

### Examples

**Example 1**
```
Input:  n = 6, ids = [1, 1, 1, 2, 2, 3], m = 2
Output: 2
```
- Frequencies: {1:3, 2:2, 3:1}
- Remove all 1 item of type 3 (costs 1), remove all 2 of type 2 (costs 2) → total = 3 > 2
- Better: just remove type 3 (cost 1) and type 2 partially... → remove type 3 (1 item) + 1 of type 2 → still 2 types remain
- Optimal: remove type 3 entirely (1 item) + 1 item of type 2 → remaining distinct = 2

**Example 2**
```
Input:  n = 6, ids = [1, 2, 3, 1, 2, 2], m = 3
Output: 1
```
- Frequencies: {1:2, 2:3, 3:1}
- Remove type 3 (1 item) + type 1 (2 items) = 3 items → only type 2 remains

### Function Signature

```cpp
int deleteProducts(vector<int> ids, int m);
```

### Returns
`INTEGER` — the minimum number of distinct IDs remaining after removals

### Constraints
- `1 ≤ n ≤ 100,000`
- `1 ≤ ids[i] ≤ 1,000,000`
- `1 ≤ m ≤ 100,000`

---

### ✅ Solution

#### Approach: Greedy — Remove Smallest Groups First

To minimize the number of distinct IDs, we should **eliminate entire ID groups** using as few removals as possible. The greedy strategy is to remove groups with the **smallest frequency first** (cheapest to fully eliminate).

**Steps:**
1. Count frequency of each ID.
2. Collect all frequencies into a vector and **sort ascending**.
3. Greedily subtract each frequency from `m`. If `m >= freq`, remove that entire group (reduce distinct count by 1). Otherwise, stop.

**Time Complexity:** O(n log n)  
**Space Complexity:** O(n)

```cpp
#include <bits/stdc++.h>
using namespace std;

int deleteProducts(vector<int> ids, int m) {
    if (m >= (int)ids.size()) return 0;  // can remove everything

    // Step 1: Count frequencies
    map<int, int> freq;
    for (int id : ids) freq[id]++;

    // Step 2: Collect and sort frequencies ascending
    vector<int> counts;
    for (auto& p : freq) counts.push_back(p.second);
    sort(counts.begin(), counts.end());

    // Step 3: Greedily eliminate smallest groups
    int remaining = counts.size();
    for (int count : counts) {
        if (m >= count) {
            m -= count;
            remaining--;
        } else {
            break;
        }
    }

    return remaining;
}
```

#### Dry Run (Example 1)
```
ids = [1,1,1,2,2,3], m = 2
freq = {1:3, 2:2, 3:1}
counts (sorted) = [1, 2, 3]
remaining = 3

count=1: m=2 >= 1 → m=1, remaining=2
count=2: m=1 < 2  → stop

Answer = 2 ✅
```

#### Dry Run (Example 2)
```
ids = [1,2,3,1,2,2], m = 3
freq = {1:2, 2:3, 3:1}
counts (sorted) = [1, 2, 3]
remaining = 3

count=1: m=3 >= 1 → m=2, remaining=2
count=2: m=2 >= 2 → m=0, remaining=1
count=3: m=0 < 3  → stop

Answer = 1 ✅
```

---

## Summary Table

| # | Problem | Approach | Time | Space |
|---|---------|----------|------|-------|
| 1 | Complementary Pairs | Bitmask + HashMap | O(26n) | O(n) |
| 2 | Pipeline Stability Streak | Linear scan | O(n×m) | O(1) |
| 3 | Shortest Substring Containing Characters | Sliding Window | O(n) | O(1) |
| 4 | Smart Sale | Greedy (sort by freq) | O(n log n) | O(n) |

---

*Nebius Early Assessment — Questions & Solutions*