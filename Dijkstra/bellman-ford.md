# **INTRODUCTION TO BELLMAN-FORD (SHORTEST PATH WITH LIMITS)**

## 1. Concept (in one line)
**Rumour spreading in rounds.** In each round, **every road** gets one chance to pass on a cheaper price to the next city. After round `i`, every city knows its cheapest price using **at most `i` roads**.

> Works with **negative** costs, because it never declares a city "final" early – it just keeps relaxing every edge, round after round.

---

## 2. Dijkstra vs Bellman-Ford
**Dijkstra = pick the cheapest city next. Bellman-Ford = try every edge, again and again.**

| | Dijkstra | Bellman-Ford |
|---|---|---|
| Next to process | cheapest city from a **min-heap** | **every edge**, every round |
| Negative costs | ✗ wrong answers | ✓ works |
| Negative cycle | – | ✓ can **detect** it |
| "At most K edges / stops" | needs extra state `{cost, node, used}` | ✓ just run **K rounds** |
| Time | O((V + E) log V) | O(V · E), or **O(K · E)** with a limit |
| Code | heap, stale check | two loops |

> Uber LC 787: "cheapest flight with at most k stops" → Bellman-Ford with k + 1 rounds.

---

## 3. The pieces
1. **`dist[]`** – best cost so far; ∞ everywhere, `dist[src] = 0`
2. **Edge list** – `{u, v, w}`; no adjacency list needed
3. **Relax an edge** – same check as Dijkstra:

        if (dist[u] != INF && dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
        }

4. **Rounds** – a shortest path uses at most `V − 1` edges, so `V − 1` rounds are always enough
5. **Extra round = cycle check** – if anything still improves in round `V`, there is a **negative cycle** (you can go round it forever and keep getting cheaper)

---

## 4. Dry run
    A→B 4,  A→C 5,  C→B -3,  B→D 2      (source A, 4 nodes → 3 rounds)

| Round | Relax (in edge order) | dist A, B, C, D |
|---|---|---|
| start | – | 0, ∞, ∞, ∞ |
| 1 | A→B 4 ✓, A→C 5 ✓, C→B 5−3=**2** < 4 ✓, B→D 2+2=**4** ✓ | 0, 2, 5, 4 |
| 2 | nothing improves | 0, 2, 5, 4 |
| 3 | nothing improves → can stop early | 0, 2, 5, 4 |

Result `[0, 2, 5, 4]` – the **negative** road C→B makes A→C→B (2) cheaper than A→B (4). Dijkstra would have finalised B = 4 before seeing C→B, and got it wrong.

> In round 1 the edges chained (A→C then C→B then B→D) – fine for plain shortest path. For "at most K edges" you must stop that – see section 6.

---

## 5. Template (memorise)
**"V − 1 rounds. Each round, relax every edge. One more round: if anything improves, negative cycle."**

    int[] bellmanFord(int n, int[][] edges, int src) {
        final int INF = Integer.MAX_VALUE;
        int[] dist = new int[n];
        Arrays.fill(dist, INF);
        dist[src] = 0;

        for (int round = 1; round <= n - 1; round++) {
            boolean changed = false;
            for (int[] e : edges) {
                int u = e[0], v = e[1], w = e[2];
                if (dist[u] != INF && dist[u] + w < dist[v]) {   // relax
                    dist[v] = dist[u] + w;
                    changed = true;
                }
            }
            if (!changed) break;                                  // early exit: nothing moved
        }

        for (int[] e : edges) {                                   // round V: cycle check
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != INF && dist[u] + w < dist[v]) return null;   // negative cycle
        }
        return dist;                                              // INF = unreachable
    }

> Undirected graph: add both `{u, v, w}` and `{v, u, w}` to the edge list (and a negative undirected edge is already a negative cycle).

---

## 6. Variation: at most K edges (LC 787)
Run exactly **K rounds** and **copy the array** each round, so every relaxation reads **last round's** prices. Then one round adds **exactly one** more edge.

    int[] dist = new int[n];
    Arrays.fill(dist, INF);
    dist[src] = 0;
    for (int round = 0; round < K; round++) {          // K edges = K rounds
        int[] next = dist.clone();                     // write here
        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != INF && dist[u] + w < next[v])   // read from dist
                next[v] = dist[u] + w;
        }
        dist = next;
    }

**Why the copy matters:** `0→1 (1), 1→2 (1), 2→3 (1), 0→2 (5)`, at most 2 edges, 0 → 3

| | dist 0, 1, 2, 3 | |
|---|---|---|
| start | 0, ∞, ∞, ∞ | |
| round 1 **with copy** | 0, 1, 5, ∞ | 1→2 read the old dist[1] = ∞ → no chaining |
| round 2 **with copy** | 0, 1, 2, **6** | 2→3 read the old dist[2] = 5 → answer **6** ✓ |
| round 1 **without copy** | 0, 1, 2, **3** | chained 3 edges in one round ✗ |

> LC 787: "k **stops**" = k + 1 **flights** → `round <= k`.

---

## 7. When to use it (recognise)
1. **Negative** edge costs
2. "Is there a **negative cycle**?" / "arbitrage" / "can the cost go to −∞"
3. "At most **K** edges / stops / steps"

| Signal | Use |
|---|---|
| All edges cost the same | **BFS** |
| Costs differ, all ≥ 0 | **Dijkstra** |
| **Negative** costs, one source | **Bellman-Ford** |
| **Negative cycle** detection | **Bellman-Ford** + one extra round |
| "At most K stops / edges" | **Bellman-Ford, K rounds, copy array** (LC 787) |
| All pairs, small V (≤ 400) | **Floyd-Warshall** O(V³) |

---

## 8. Complexity
- Time **O(V · E)** – up to V − 1 rounds, each relaxes every edge
- With a K-edge limit: **O(K · E)**
- Space **O(V)** (two arrays for the K version)

---

## 9. Common mistakes
- `dist[u] + w` when `dist[u]` is `MAX_VALUE` → overflow to a negative number → **always check `dist[u] != INF` first**
- K-edge version **without copying** → edges chain inside one round → too many edges used
- "k stops" vs "k edges" off by one → stops = edges − 1
- Stopping at `V − 2` rounds → shortest path can need `V − 1` edges
- Using it when Dijkstra fits (all costs ≥ 0, no limit) → correct but slower
- Large costs → use `long`

---

## 10. Interview script
1. "Negative edges or a limit on the number of edges → Bellman-Ford; otherwise Dijkstra"
2. `dist[]` = ∞, `dist[src] = 0`, edge list
3. Relax every edge, `V − 1` rounds (or `K` rounds with a copied array)
4. One extra round: still improving → negative cycle
5. O(V · E) or O(K · E); mention the Dijkstra `{cost, node, used}` alternative for LC 787

---

## 11. Practice ladder
1. [GfG Bellman-Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) – plain template + negative cycle check
2. [LC 743](https://leetcode.com/problems/network-delay-time/) Network Delay Time – solve again with Bellman-Ford, compare with Dijkstra
3. [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) Cheapest Flights Within K Stops – K rounds + copy (**asked at Uber**)
