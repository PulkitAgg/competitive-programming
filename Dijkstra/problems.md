Here we have discussed shortest path problems (concept and template: [intro.md](./intro.md))
1. BFS - all edges cost the same [Link](#problems-based-on-bfs)  
2. Dijkstra - different non-negative costs [Link](#problems-based-on-dijkstra)  
3. Bellman-Ford - limit on number of edges [Link](#problems-based-on-bellman-ford)  

> Solutions are inside **Show solution** blocks – try first, then open.

---

# Problems based on BFS

### 1. Shortest Path in Binary Matrix  
  n x n grid of 0/1. Shortest clear path (only 0s) from top-left to bottom-right, moving in **8 directions**. Length = number of cells. -1 if none.  
  #### Question Link - https://leetcode.com/problems/shortest-path-in-binary-matrix/  
  ##### Note: Every step costs 1 → BFS gives the shortest path. Mark visited when **adding** to the queue.  
<details><summary>Show solution</summary>

```java
public int shortestPathBinaryMatrix(int[][] grid) {
    int n = grid.length;
    if (grid[0][0] == 1 || grid[n - 1][n - 1] == 1) return -1;
    Deque<int[]> q = new ArrayDeque<>();
    q.offer(new int[]{0, 0, 1});                 // {r, c, length}
    grid[0][0] = 1;                              // visited
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        int r = cur[0], c = cur[1], len = cur[2];
        if (r == n - 1 && c == n - 1) return len;
        for (int dr = -1; dr <= 1; dr++)
            for (int dc = -1; dc <= 1; dc++) {
                int nr = r + dr, nc = c + dc;
                if (nr >= 0 && nc >= 0 && nr < n && nc < n && grid[nr][nc] == 0) {
                    grid[nr][nc] = 1;
                    q.offer(new int[]{nr, nc, len + 1});
                }
            }
    }
    return -1;
}
```
Time O(n²), Space O(n²)
</details>

---

# Problems based on Dijkstra

### 2. Network Delay Time  
  Nodes 1..n, `times[i] = [u, v, w]` directed edge. Signal sent from k. Minimum time for **all** nodes to receive it, or -1.  
  #### Question Link - https://leetcode.com/problems/network-delay-time/  
  ##### Note: Plain Dijkstra. Answer = **max** of `dist[]` (the last node to receive it). Nodes are 1-indexed → size `n + 1`.  
<details><summary>Show solution</summary>

```java
public int networkDelayTime(int[][] times, int n, int k) {
    List<List<int[]>> graph = new ArrayList<>();
    for (int i = 0; i <= n; i++) graph.add(new ArrayList<>());
    for (int[] t : times) graph.get(t[0]).add(new int[]{t[1], t[2]});

    int[] dist = new int[n + 1];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[k] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));
    pq.offer(new int[]{k, 0});

    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int node = cur[0], d = cur[1];
        if (d > dist[node]) continue;
        for (int[] nb : graph.get(node)) {
            int next = nb[0], w = nb[1];
            if (d + w < dist[next]) {
                dist[next] = d + w;
                pq.offer(new int[]{next, dist[next]});
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == Integer.MAX_VALUE) return -1;   // unreachable
        ans = Math.max(ans, dist[i]);
    }
    return ans;
}
```
Time O((V + E) log V), Space O(V + E)
</details>

### 3. Path With Minimum Effort (Uber pattern: DFS + binary search → Dijkstra)  
  Grid of heights. Effort of a path = **largest** absolute height difference between two consecutive cells. Minimum effort from top-left to bottom-right.  
  #### Question Link - https://leetcode.com/problems/path-with-minimum-effort/  
  ##### Note:  
  ```
  a) Binary search on effort + DFS: "can I reach the end using only steps <= mid?"
  b) Dijkstra with max instead of +: newEffort = max(effort, |h[next] - h[cur]|)
  ```
  Uber L4 2026 BPS: "a basic DFS evolving to Dijkstra and DFS + Binary Search".  
<details><summary>Show solution (a) Binary search + DFS</summary>

```java
private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};

public int minimumEffortPath(int[][] heights) {
    int lo = 0, hi = 1_000_000;                  // max possible difference
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canReach(heights, mid)) hi = mid;    // works → try smaller
        else lo = mid + 1;                       // fails → need bigger
    }
    return lo;
}

private boolean canReach(int[][] h, int limit) {
    int R = h.length, C = h[0].length;
    boolean[][] seen = new boolean[R][C];
    Deque<int[]> stack = new ArrayDeque<>();     // iterative DFS
    stack.push(new int[]{0, 0});
    seen[0][0] = true;
    while (!stack.isEmpty()) {
        int[] cur = stack.pop();
        if (cur[0] == R - 1 && cur[1] == C - 1) return true;
        for (int[] d : DIRS) {
            int nr = cur[0] + d[0], nc = cur[1] + d[1];
            if (nr >= 0 && nc >= 0 && nr < R && nc < C && !seen[nr][nc]
                    && Math.abs(h[nr][nc] - h[cur[0]][cur[1]]) <= limit) {
                seen[nr][nc] = true;
                stack.push(new int[]{nr, nc});
            }
        }
    }
    return false;
}
```
Time O(m·n · log(10⁶)), Space O(m·n)
</details>
<details><summary>Show solution (b) Dijkstra</summary>

```java
private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};

public int minimumEffortPath(int[][] h) {
    int R = h.length, C = h[0].length;
    int[][] effort = new int[R][C];
    for (int[] row : effort) Arrays.fill(row, Integer.MAX_VALUE);
    effort[0][0] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[2], b[2]));
    pq.offer(new int[]{0, 0, 0});                // {r, c, effort}

    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int r = cur[0], c = cur[1], e = cur[2];
        if (e > effort[r][c]) continue;          // stale
        if (r == R - 1 && c == C - 1) return e;  // target popped = final
        for (int[] d : DIRS) {
            int nr = r + d[0], nc = c + d[1];
            if (nr < 0 || nc < 0 || nr >= R || nc >= C) continue;
            int ne = Math.max(e, Math.abs(h[nr][nc] - h[r][c]));   // max, not +
            if (ne < effort[nr][nc]) {
                effort[nr][nc] = ne;
                pq.offer(new int[]{nr, nc, ne});
            }
        }
    }
    return 0;
}
```
Time O(m·n · log(m·n)), Space O(m·n)
</details>

---

# Problems based on Bellman-Ford

### 4. Cheapest Flights Within K Stops (Asked in Uber)  
  n cities, `flights[i] = [from, to, price]`. Cheapest price from src to dst with **at most k stops**, else -1.  
  #### Question Link - https://leetcode.com/problems/cheapest-flights-within-k-stops/  
  ##### Note: At most k stops = at most **k + 1 flights**. Bellman-Ford: k + 1 rounds, each round relaxes every flight using the **previous** round's prices (copy the array) so one round = one more flight.  
<details><summary>Show solution</summary>

```java
public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    for (int round = 0; round <= k; round++) {   // k + 1 flights
        int[] next = dist.clone();               // use last round's prices only
        for (int[] f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < next[v]) {
                next[v] = dist[u] + w;
            }
        }
        dist = next;
    }
    return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
}
```
Time O(k · E), Space O(n)
</details>
