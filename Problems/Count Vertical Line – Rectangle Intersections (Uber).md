# Count Vertical Line – Rectangle Intersections (Uber)

Asked at Uber: L5A BPS (Apr 2026, rejected), Senior SE round 1 (Glassdoor), SDE2 onsite (older variant with horizontal lines).
Interviewer hint: "binary search".

## Problem
On an XY plane you have:
- `n` vertical lines of infinite length, each given by its x-coordinate: `lines[i] = x`
- `m` axis-aligned rectangles, each given as `rect[j] = [x1, y1, x2, y2]` (bottom-left, top-right), `x1 < x2`, `y1 < y2`

Count the total number of intersection points between the lines and the rectangle edges:
- A line passing through a rectangle crosses its top and bottom edges → **2 points**
- A line exactly on a rectangle's left or right edge (`x == x1` or `x == x2`) → **0 points** (edge-on-edge overlap)
- A line outside the rectangle → 0 points

So a line at `x` crosses rectangle `[x1, y1, x2, y2]` only when **`x1 < x < x2`** (strict). The y-values don't matter.

Constraints (assumed): `1 <= n, m <= 10^5`, coordinates in `[-10^9, 10^9]`, lines not sorted. Answer can exceed `int` → return `long`.

Questions to ask the interviewer: can two lines share the same x (do both count)? Can rectangles overlap?

## Examples
| lines | rects | output | why |
|---|---|---|---|
| [1, 3, 5] | [[0,0,4,2]] | 4 | lines 1, 3 inside (0, 4) |
| [1, 3, 5] | [[0,0,4,2], [3,1,6,5]] | 6 | rect 2: only line 5 (line 3 is on its edge) |
| [2, 4] | [[2,0,4,3]] | 0 | both lines on the edges |
| [10] | [[0,0,5,5]] | 0 | line outside |
| [1, 2, 3, 4, 5] | [[0,0,6,1], [1,0,5,1]] | 16 | 5 lines → 10, lines 2,3,4 → 6 |

## Solution 1: Brute force – O(n · m) time, O(1) space
```java
class Solution {
    public long getCount(int[][] rect, int[] lines) {
        long count = 0;
        for (int i = 0; i < rect.length; i++) {
            int x1 = rect[i][0], x2 = rect[i][2];
            for (int j = 0; j < lines.length; j++) {
                if (lines[j] > x1 && lines[j] < x2) {   // strictly inside
                    count += 2;                          // top + bottom edge
                }
            }
        }
        return count;
    }
}
```

## Solution 2: Sort + binary search – O((n + m) log n) time, O(n) space
Idea: after sorting, the lines strictly inside (x1, x2) form one block.
- `left`  = first index with line > x1   (excludes lines on x1)
- `right` = first index with line >= x2  (excludes lines on x2 and beyond)
- lines inside = `right - left`, points = `2 * (right - left)`

```java
import java.util.Arrays;

class Solution {
    public long getCount(int[][] rect, int[] lines) {
        int[] sorted = lines.clone();                          // don't modify the caller's array
        Arrays.sort(sorted);                                   // O(n log n), once

        long count = 0;
        for (int[] r : rect) {
            int x1 = r[0], x2 = r[2];
            int left  = firstGreater(sorted, x1);              // first line > x1
            int right = firstGreaterOrEqual(sorted, x2);       // first line >= x2
            if (right > left) count += 2L * (right - left);    // 2L → long multiply
        }
        return count;
    }

    // first index with a[i] > x  (a.length if none)
    private int firstGreater(int[] a, int x) {
        int lo = 0, hi = a.length;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] > x) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }

    // first index with a[i] >= x  (a.length if none)
    private int firstGreaterOrEqual(int[] a, int x) {
        int lo = 0, hi = a.length;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] >= x) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
}
```

Trace: lines [1, 2, 3, 4, 5], rect (1, 5)
- firstGreater(1) = index 1 (value 2)
- firstGreaterOrEqual(5) = index 4 (value 5)
- inside = 4 - 1 = 3 (lines 2, 3, 4) → 6 points

## Mistakes to avoid
- Stopping at a line equal to x1 → search for first line **> x1**, not "x1 or less"
- Walking from `left` to count lines → still O(n · m); use a second binary search and subtract
- `hi = a.length - 1` → can't represent "not found"; use `hi = a.length`
- `count` as `int` → overflow; use `long` and `2L * (...)`
- `Arrays.sort(lines)` modifies the input → sort a copy

## Memory line
"Only x matters: x1 < x < x2 → 2 points. Sort lines; first > x1, first >= x2; subtract; × 2."

## Follow-up (older Uber variant)
Also given horizontal lines `y = c`: they cross a rectangle's left and right edges when `y1 < c < y2`.
Sort them separately and do the same two binary searches on `[y1, y2]`.

## Practice on LeetCode (same technique)
- LC 34  Find First and Last Position – the two binary searches
- LC 2300 Successful Pairs of Spells and Potions – sort one array, binary search per query
- LC 2563 Count the Number of Fair Pairs – count values in a range, long answer
- LC 2251 Number of Flowers in Full Bloom – same problem counted per line (answer = 2 × sum, inclusive bounds)
