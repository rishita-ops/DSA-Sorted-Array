# DSA — Check if an Array is Sorted

A clean, focused C++ implementation that determines whether a given array is sorted in **non-decreasing order**. The solution uses a single linear pass with an **optimistic flag and early exit** — the same pattern seen in palindrome checking — and correctly handles equal consecutive elements, negative numbers, and single-element arrays. Simple in scope, but precise in what it tests and what it assumes.

---

## Problem Statement

Given an array of `n` integers entered by the user, determine whether the array is sorted in **non-decreasing (ascending) order**.

**Example Input:**
```
Enter the size of array: 5
Enter the elements of array: 1 2 3 4 5
```

**Example Output:**
```
The array is sorted.
```

---

**Example Input:**
```
Enter the size of array: 5
Enter the elements of array: 1 3 2 4 5
```

**Example Output:**
```
The array is not sorted.
```

---

## The Code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    int n;
    cout << "Enter the size of array: ";
    cin >> n;

    int arr[n];
    cout << "Enter the elements of array: ";
    for(int i = 0; i < n; i++)
        cin >> arr[i];

    bool sorted = true;

    for(int i = 1; i < n; i++)
    {
        if(arr[i] < arr[i-1])
        {
            sorted = false;
            break;
        }
    }

    if(sorted)
        cout << "The array is sorted." << endl;
    else
        cout << "The array is not sorted." << endl;

    return 0;
}
```

---

## How It Works

1. **Read input** — The user provides `n` and fills the array.
2. **Optimistic initialization** — `sorted` is set to `true`. The loop only looks for a reason to disprove it.
3. **Backward comparison starting at `i = 1`** — Each element is compared to its immediate predecessor. If any element is **strictly less than** the one before it (`arr[i] < arr[i-1]`), the order is violated.
4. **Early exit** — The moment a violation is found, `sorted` is set to `false` and the loop breaks. No further comparisons are needed.
5. **Output** — The result is printed based on the final value of `sorted`.

---

## Non-Decreasing vs. Strictly Ascending — A Critical Distinction

The condition used is:

```cpp
if(arr[i] < arr[i-1])
```

This flags a violation **only when an element is strictly less than its predecessor**. Equal consecutive elements (`arr[i] == arr[i-1]`) pass through without triggering the flag.

This means the algorithm checks for **non-decreasing order** — not strictly ascending order.

| Array | Strictly Ascending? | Non-Decreasing? | This Code Says |
|-------|--------------------|-----------------| ---------------|
| `{1, 2, 3, 4, 5}` | ✅ Yes | ✅ Yes | Sorted ✅ |
| `{1, 1, 2, 3, 3}` | ❌ No | ✅ Yes | Sorted ✅ |
| `{1, 3, 2, 4, 5}` | ❌ No | ❌ No | Not Sorted ✅ |
| `{5, 4, 3, 2, 1}` | ❌ No | ❌ No | Not Sorted ✅ |

To check **strictly ascending** order instead, the condition would be `arr[i] <= arr[i-1]` — rejecting equal elements as well.

---

## The Comparison Direction — Why `arr[i] < arr[i-1]`

The loop starts at `i = 1` and looks **backward** — comparing the current element to the one before it. This is equivalent to looking forward (`arr[i] > arr[i+1]`), but avoids an off-by-one at the end of the array:

```
Backward (this code):  i from 1 to n-1  →  compare arr[i] with arr[i-1]  ← safe
Forward (alternative): i from 0 to n-2  →  compare arr[i] with arr[i+1]  ← also safe
```

Both are correct. The backward approach starting at `i = 1` is slightly more natural — the first element has no predecessor to compare against, so the loop simply skips it by starting at index 1.

---

## Algorithm (Pseudocode)

```
read n
read arr[0..n-1]

sorted ← true

for i from 1 to n-1:
    if arr[i] < arr[i-1]:
        sorted ← false
        break

if sorted:
    print "The array is sorted."
else:
    print "The array is not sorted."
```

---

## Dry Run

**Input:** `arr[] = {3, 5, 5, 7, 9}`, `n = 5`

| `i` | `arr[i]` | `arr[i-1]` | `arr[i] < arr[i-1]`? | `sorted` |
|-----|----------|------------|----------------------|----------|
| 1   | 5        | 3          | 5 < 3 → ❌           | true     |
| 2   | 5        | 5          | 5 < 5 → ❌           | true     |
| 3   | 7        | 5          | 7 < 5 → ❌           | true     |
| 4   | 9        | 7          | 9 < 7 → ❌           | true     |

**`sorted` remains `true`**
**Output:** `The array is sorted.` ✅
*(Equal elements at positions 1 and 2 correctly accepted)*

---

**Input:** `arr[] = {1, 4, 3, 7, 9}`, `n = 5`

| `i` | `arr[i]` | `arr[i-1]` | `arr[i] < arr[i-1]`? | `sorted` |
|-----|----------|------------|----------------------|----------|
| 1   | 4        | 1          | 4 < 1 → ❌           | true     |
| 2   | 3        | 4          | 3 < 4 → ✅ **break** | **false** |

**Output:** `The array is not sorted.` ✅

---

## Complexity Analysis

| Metric | Complexity |
|--------|------------|
| Time   | **O(n)** — at most `n-1` comparisons in the worst case (sorted array); as few as 1 in the best case |
| Space  | **O(n)** — array of size `n` stored in memory; O(1) auxiliary space beyond that |

> **Best case — O(1):** If `arr[1] < arr[0]`, the loop exits after a single comparison regardless of array size.
> **Worst case — O(n):** If the array is sorted (or the violation is at the very last pair), all `n-1` comparisons are made.

---

## Edge Cases

| Scenario | Loop Executes? | Output |
|----------|---------------|--------|
| `n = 1` (single element) | No (`i = 1` to `0` → never runs) | `The array is sorted.` ✅ |
| `n = 2`, increasing `{3, 7}` | One comparison, passes | `The array is sorted.` ✅ |
| `n = 2`, decreasing `{7, 3}` | One comparison, fails | `The array is not sorted.` ✅ |
| All equal `{5, 5, 5, 5}` | All pass (`==` not flagged) | `The array is sorted.` ✅ |
| All negative, sorted `{-5, -3, -1}` | All pass | `The array is sorted.` ✅ |
| All negative, unsorted `{-1, -3, -5}` | Fails at `i=1` | `The array is not sorted.` ✅ |
| `n = 0` | Undefined ⚠️ | Loop skipped, output: sorted — but reading `arr[0]` earlier is undefined behavior |

> **Zero input (`n = 0`):** The loop is safely skipped, but the input reading loop `for(int i=0; i<0; i++)` also doesn't execute, leaving the VLA `arr[0]` technically undefined. In practice no crash occurs, but `n = 0` is an unvalidated edge case.

---

## The Optimistic Flag Pattern

This code uses the same **optimistic flag** pattern seen in the palindrome checker:

```cpp
bool sorted = true;       // assume true
// loop only looks for a counterexample
if (violation found) { sorted = false; break; }
```

The flag starts as `true` and the loop's only job is to find a single reason to flip it to `false`. If no reason is found after a full pass, the assumption holds. This pattern is broadly applicable — palindrome checking, sorted checking, validity checking — any time you're verifying a property that must hold for every element.

---

## Checking for Different Sort Orders

The current code checks **non-decreasing (ascending)**. The same structure applies to other orderings with a one-character change:

| Order to Check | Condition | Example Valid Input |
|----------------|-----------|---------------------|
| Non-decreasing *(this code)* | `arr[i] < arr[i-1]` | `{1, 1, 2, 3}` |
| Strictly ascending | `arr[i] <= arr[i-1]` | `{1, 2, 3, 4}` |
| Non-increasing (descending) | `arr[i] > arr[i-1]` | `{4, 3, 2, 2}` |
| Strictly descending | `arr[i] >= arr[i-1]` | `{4, 3, 2, 1}` |

---

## A Note on `#include <bits/stdc++.h>` and VLA

**`bits/stdc++.h`:** The only header actually needed here is `#include <iostream>`. The GCC-specific convenience header compiles correctly but is not portable to MSVC and is not recommended in production or interview code at product companies.

**`int arr[n]`:** Variable Length Array — a GCC/C99 extension, not standard C++. For portable code, use `std::vector<int> arr(n)`.

---

## Repository Structure

```
DSA-Array-Sorted-Check/
│
├── sorted_check.cpp      # Main C++ implementation
└── README.md             # Project documentation
```

---

## How to Compile and Run

**Prerequisites:** GCC / G++

```bash
# Clone the repository
git clone https://github.com/rishita-ops/DSA-Array-Sorted-Check.git
cd DSA-Array-Sorted-Check

# Compile
g++ sorted_check.cpp -o sorted_check

# Run
./sorted_check
```

**On Windows:**
```bash
g++ sorted_check.cpp -o sorted_check.exe
sorted_check.exe
```

---

## Key Concepts Covered

- **Non-decreasing vs. strictly ascending order** — understanding what `<` catches and what it lets through
- **Optimistic flag initialization** — assuming `true` and searching for a counterexample
- **Early exit with `break`** — stopping at the first violation rather than scanning the full array
- **Backward comparison (`arr[i] < arr[i-1]`)** — why starting at `i = 1` naturally skips the boundaryless first element
- **Equal elements in sorted arrays** — why `{1, 1, 2}` is correctly classified as sorted
- **VLA (`int arr[n]`)** — GCC extension; prefer `std::vector<int>` for portability
- **`bits/stdc++.h`** — competitive programming convenience vs. portable production headers

---

## Why This Problem Matters in DSA

Sorted-order checking is not just a standalone problem — it is a prerequisite guard used across algorithms:

| Problem / Concept | Connection |
|-------------------|------------|
| Binary search | Only valid on sorted arrays — sorted check is the precondition |
| Merge step in Merge Sort | Merging two sorted halves requires knowing both are sorted |
| Two-pointer technique | Many two-pointer problems assume sorted input |
| LeetCode #1752 (Check if Array is Sorted and Rotated) | Direct extension — sorted check on a rotated array |
| LeetCode #275 (H-Index II) | Requires a sorted citations array — sorted check as input validation |
| LeetCode #941 (Valid Mountain Array) | A constrained sorted check — strictly increasing then strictly decreasing |
| Insertion sort inner condition | `arr[j] < arr[j-1]` in insertion sort is this exact condition inside the sort itself |

The ability to verify sorted order cleanly and efficiently underpins a significant portion of array algorithm design.

---

## Contributing

Contributions are welcome. Consider adding:
- A **descending order check** version
- A **strictly ascending check** version (reject equal elements)
- A version that also **reports the index of the first violation**
- Input validation for `n = 0` and negative `n`
- Implementations in Python, Java, or JavaScript

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature description"
git push origin feature/your-feature
# Then open a Pull Request
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).

---

*Part of a structured DSA practice series — fundamentals, done right.*
