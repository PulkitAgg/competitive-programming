# **INTRODUCTION TO DIJKSTRA (SHORTEST PATH)**

## 1. Concept (in one line)
**Delivery app finding the fastest route.** Always deal next with the place you can reach **soonest**. Once dealt with, its time is **final** – nothing found later can beat it.

> Works because costs are **never negative**: any other route to the nearest place goes through somewhere already at least as far, plus more road.

---

## 2. BFS vs Dijkstra
**Dijkstra = BFS with the queue replaced by a min-heap ordered by distance.**

| | BFS | Dijkstra |
|---|---|---|
| Edge cost | all 1 (or none) | different, all ≥ 0 |
| Next to process | oldest in a **queue** | **cheapest** in a **min-heap** |
| Answer | fewest steps | lowest total cost |
| Time | O(V + E) | O((V + E) log V) |

> Uber: "DFS/BFS evolving to Dijkstra" = start unweighted (BFS/DFS), interviewer adds weights → swap queue for heap.

---

## 3. The pieces
1. **`dist[]`** – best cost found so far; ∞ everywhere, `dist[src] = 0`
2. **Min-heap of `{node, dist}`** – cheapest on top
3. **Relax an edge** – at `node` with distance `d`, edge to `next` costing `w`:

        if (d + w < dist[next]) {      // faster route found
            dist[next] = d + w;
            heap.add({next, d + w});
        }

4. **Stale entry** – an old, worse copy left in the heap after an update. Skip it when popped: `if (d > dist[node]) continue;` (lazy deletion – Java `PriorityQueue` can't update in place)

---

## 4. Dry run
    A→B 4,  A→C 1,  C→B 2,  B→D 1,  C→D 5      (source A)

| Pop | Relax | dist A, B, C, D |
|---|---|---|
| A,0 | A→B 4 ✓, A→C 1 ✓ | 0, 4, 1, ∞ |
| C,1 | C→B 1+2=**3** < 4 ✓, C→D 6 ✓ | 0, **3**, 1, 6 |
| B,3 | B→D 3+1=**4** < 6 ✓ | 0, 3, 1, **4** |
| B,4 | stale (4 > 3) skip | |
| D,4 | – | |
| D,6 | stale skip | |

Result `[0, 3, 1, 4]` – the **direct** road is not always the fastest (A→B 4 vs A→C→B 3).

---

## 5. Template (memorise)
**"Pop the cheapest. Skip if stale. Relax neighbours: if d + w is better, update and push."**

    int[] dijkstra(int n, int[][] edges, int src) {
        List<List<int[]>> graph = new ArrayList<>();          // graph.get(u) = {v, w}
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) graph.get(e[0]).add(new int[]{e[1], e[2]});
        // undirected: also graph.get(e[1]).add(new int[]{e[0], e[2]});

        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
        pq.offer(new int[]{src, 0});

        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            int node = cur[0], d = cur[1];
            if (d > dist[node]) continue;                     // stale

            for (int[] nb : graph.get(node)) {
                int next = nb[0], w = nb[1];
                if (d + w < dist[next]) {                      // relax
                    dist[next] = d + w;
                    pq.offer(new int[]{next, dist[next]});
                }
            }
        }
        return dist;                                           // MAX_VALUE = unreachable
    }

> Grid version: state = `{r, c, dist}`, neighbours = 4 directions, `dist[][]`.  
> Early exit: if you only need one target, `return d` when it is popped.

---

## 6. When to use it (recognise)
1. **Shortest / cheapest / fastest / minimum total** cost
2. Edges have **different, non-negative** costs
3. **One source** (or fixed start)

| Signal | Use |
|---|---|
| All edges cost the same | **BFS** |
| Costs differ, all ≥ 0 | **Dijkstra** |
| **Negative** costs | **Bellman-Ford** ([intro](./bellman-ford.md)) |
| "At most K stops / edges" | **Bellman-Ford with K+1 rounds** (LC 787) |
| Path cost = **largest single step** | Dijkstra with `max` instead of `+` (LC 1631) |
| "Minimum X such that a path exists" | **Binary search on X + DFS/BFS** (LC 1631, LC 778) |

---

## 7. Variation: minimax path (path cost = worst step)
Replace `d + w` with `Math.max(d, w)`:

    int ne = Math.max(e, Math.abs(h[nr][nc] - h[r][c]));
    if (ne < effort[nr][nc]) { effort[nr][nc] = ne; pq.offer(...); }

Still correct: the path cost never decreases as the path grows.

**Alternative – binary search on the answer:**
- Guess a limit `mid`. Can you reach the end using only steps ≤ `mid`? (DFS/BFS)
- If yes, try smaller (`hi = mid`); if no, larger (`lo = mid + 1`)
- O(m·n · log(range))

---

## 8. Complexity
- Time **O((V + E) log V)** – each edge pushes at most once, each heap op is log
- Space **O(V + E)**

---

## 9. Common mistakes
- Normal `Queue` instead of heap → that is BFS, wrong with weights
- Forgetting the stale check → still correct, but slower
- Negative weights → wrong answers (use Bellman-Ford)
- Nodes labelled **1..n** → arrays of size `n + 1`
- `d + w` overflow → use `long` if costs are large
- Heap comparator on the wrong field (`a[0]` is the node, `a[1]` is the distance)

---

## 10. Interview script
1. "Unweighted → BFS. Weighted, non-negative → Dijkstra: BFS with a min-heap"
2. Build adjacency list, `dist[]` = ∞, heap with source
3. Pop cheapest, skip stale, relax neighbours
4. O((V + E) log V)
5. Mention limits: negative edges → Bellman-Ford; K stops → Bellman-Ford K+1 rounds

---

## 11. Practice ladder
1. [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) Shortest Path in Binary Matrix – BFS warm-up
2. [LC 743](https://leetcode.com/problems/network-delay-time/) Network Delay Time – plain Dijkstra
3. [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) Path With Minimum Effort – grid + minimax / binary search (**Uber pattern**)
4. [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) Cheapest Flights Within K Stops – Bellman-Ford (**asked at Uber**)
5. [LC 778](https://leetcode.com/problems/swim-in-rising-water/) Swim in Rising Water – same as 1631
