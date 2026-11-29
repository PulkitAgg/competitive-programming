# BFS & DFS Cheat Sheet

> **Memory hook: "N-N-V, then Q or S."**
> **N**ode, **N**eighbours, **V**isited. Then use a **Q**ueue for BFS or a **S**tack (or recursion) for DFS.
> A tree is a graph that carries its own neighbour list and doesn't need Visited.

---

## 1. The one idea

BFS and DFS only ever ask one question: **"what are the neighbours of `u`?"**

A graph, a tree, a grid and a puzzle state all look the same to the algorithm. The only difference is how you answer that question. Before writing any code, answer these three:

1. **Node**: what is one node? (`int`, `TreeNode`, `(r, c)`, `String`)
2. **Neighbours**: how do I get them?
3. **Visited**: how do I avoid visiting a node twice?

| Algorithm | Container | Explores | Guarantees |
|---|---|---|---|
| BFS | Queue (FIFO) | Level by level, like ripples | Shortest path when every edge costs the same |
| DFS | Stack / recursion (LIFO) | Deep first, then backtracks | Nothing about distance |

---

## 2. N-N-V table

| Structure | Node | Neighbours of `u` | Visited |
|---|---|---|---|
| Adjacency list | `int` | `adj.get(u)` | `boolean[n]` |
| Adjacency matrix | `int` | `v` in `0..n-1` where `m[u][v]==1` | `boolean[n]` |
| String graph | `String` | `map.getOrDefault(u, List.of())` | `Set<String>` |
| Grid | `(r, c)` | 4 directions, bounds-checked | `boolean[R][C]`, or overwrite the cell |
| Binary tree | `TreeNode` | `left`, `right` (non-null) | **not needed** |
| N-ary tree | `Node` | `u.children` | **not needed** |
| State puzzle | `String` / encoded int | generated moves | `Set` |

**If you can fill in one row of this table for a new problem, the code writes itself.**

---

## 3. Building the graph

```java
// Edge list -> adjacency list (90% of problems)
int[][] edges = {{0,1},{0,2},{1,3},{2,3},{3,4}};
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int[] e : edges) {
    adj.get(e[0]).add(e[1]);
    adj.get(e[1]).add(e[0]);   // drop this line for a DIRECTED graph
}

// Weighted:      List<List<int[]>>, where each entry is {neighbour, weight}
// String nodes:  Map<String, List<String>>, visited = Set<String>

// Adjacency matrix: neighbours = scan the whole row (that's why it's O(V^2))
for (int v = 0; v < n; v++) if (m[u][v] == 1) { /* v is a neighbour */ }
```

Sample graph used below:

```
      0
     / \
    1   2        adj:  0 -> [1, 2]
     \ /               1 -> [0, 3]
      3                2 -> [0, 3]
      |                3 -> [1, 2, 4]
      4                4 -> [3]
```

---

## 4. Side-by-side templates

### 4.1 BFS: Graph vs Tree

```java
// GRAPH                                  // TREE
Deque<Integer> q = new ArrayDeque<>();    Deque<TreeNode> q = new ArrayDeque<>();
q.offer(src); seen[src] = true;           q.offer(root);            // no visited
while (!q.isEmpty()) {                    while (!q.isEmpty()) {
  int u = q.poll();                         TreeNode u = q.poll();
  for (int v : adj.get(u))                  if (u.left  != null) q.offer(u.left);
    if (!seen[v]) {                         if (u.right != null) q.offer(u.right);
      seen[v] = true; q.offer(v);         }
    }
}
```

### 4.2 DFS (recursive): Graph vs Tree

```java
// GRAPH                                  // TREE
void dfs(int u) {                         void dfs(TreeNode u) {
  seen[u] = true;                           if (u == null) return;   // the "guard"
  for (int v : adj.get(u))                  // process u here -> preorder
    if (!seen[v]) dfs(v);                   dfs(u.left);
}                                           // process u here -> inorder
                                            dfs(u.right);
                                            // process u here -> postorder
                                          }
```

> Preorder, inorder and postorder are all **DFS**. The only difference is **where the "process" line goes**.

### 4.3 BFS (queue) vs DFS (stack): only the container changes

```java
// BFS (queue)                              // DFS iterative (stack)
Deque<Integer> q = new ArrayDeque<>();      Deque<Integer> st = new ArrayDeque<>();
q.offer(src); seen[src] = true;             st.push(src);
while (!q.isEmpty()) {                      while (!st.isEmpty()) {
  int u = q.poll();                           int u = st.pop();
                                              if (seen[u]) continue;
                                              seen[u] = true;
  for (int v : adj.get(u))                    for (int v : adj.get(u))
    if (!seen[v]) {                             if (!seen[v]) st.push(v);
      seen[v] = true; q.offer(v);
    }
}                                           }
```

> BFS: **mark when you push**, so a node is never queued twice.
> Iterative DFS: mark when you pop, and skip nodes already seen. This keeps the true DFS order.

### 4.4 Level-by-level BFS: Graph (min steps) vs Tree (level order)

```java
// GRAPH: min steps                         // TREE: level order
int steps = 0;                              List<List<Integer>> res = new ArrayList<>();
while (!q.isEmpty()) {                      while (!q.isEmpty()) {
  int size = q.size();   // freeze level      int size = q.size();
                                              List<Integer> level = new ArrayList<>();
  for (int i = 0; i < size; i++) {            for (int i = 0; i < size; i++) {
    int u = q.poll();                           TreeNode u = q.poll();
    if (u == target) return steps;              level.add(u.val);
    for (int v : adj.get(u))                    if (u.left  != null) q.offer(u.left);
      if (!seen[v]) {                           if (u.right != null) q.offer(u.right);
        seen[v] = true; q.offer(v);
      }
  }                                           }
  steps++;                                    res.add(level);
}                                           }
```

### 4.5 Grid: BFS vs DFS

```java
// GRID BFS (shortest path)                 // GRID DFS (islands / flood fill)
int[][] D = {{1,0},{-1,0},{0,1},{0,-1}};    void dfs(int r, int c) {
Deque<int[]> q = new ArrayDeque<>();          if (r<0||c<0||r>=R||c>=C) return;
q.offer(new int[]{sr, sc});                   if (seen[r][c] || g[r][c]==WALL) return;
seen[sr][sc] = true;                          seen[r][c] = true;
while (!q.isEmpty()) {                        for (int[] d : D) dfs(r+d[0], c+d[1]);
  int[] cur = q.poll();                     }
  for (int[] d : D) {
    int r = cur[0]+d[0], c = cur[1]+d[1];
    if (r<0||c<0||r>=R||c>=C) continue;
    if (seen[r][c] || g[r][c]==WALL) continue;
    seen[r][c] = true;
    q.offer(new int[]{r, c});
  }
}
```

> Multi-source BFS (e.g. Rotting Oranges): push **all** sources into the queue before the loop starts.

### 4.6 DFS: Visit-once vs Backtracking

```java
// VISIT ONCE (components, reachability)    // BACKTRACKING (all paths)
void dfs(int u) {                           void dfs(int u, List<Integer> path) {
  seen[u] = true;                             if (u == target) {
  for (int v : adj.get(u))                      res.add(new ArrayList<>(path)); return;
    if (!seen[v]) dfs(v);                     }
}                                             for (int v : adj.get(u))
                                                if (!seen[v]) {
                                                  seen[v] = true;  path.add(v);    // choose
                                                  dfs(v, path);                    // explore
                                                  path.remove(path.size() - 1);    // un-choose
                                                  seen[v] = false;
                                                }
// Time: O(V + E)                           }
                                            // Time: exponential (2^n, n!)
```

> Rule: if you **unmark** a node (`seen[v] = false`), the complexity is no longer O(V + E).

### 4.7 Tree -> Graph (when you need to move UP the tree)

Example: 863 "All Nodes Distance K". Store parent pointers, then treat each node as having 3 neighbours: `left`, `right`, `parent`. Now you **do** need visited.

```java
Map<TreeNode, TreeNode> parent = new HashMap<>();
void build(TreeNode u, TreeNode p) {
  if (u == null) return;
  parent.put(u, p);
  build(u.left, u); build(u.right, u);
}
// neighbours of u = { u.left, u.right, parent.get(u) }  (skip nulls)
// visited = Set<TreeNode>
```

---

## 5. Dry run (sample graph, start = 0)

**BFS**

| Step | Pop | Push (unseen) | Queue after | dist |
|---|---|---|---|---|
| start | – | 0 | [0] | 0:0 |
| 1 | 0 | 1, 2 | [1, 2] | 1:1, 2:1 |
| 2 | 1 | 3 | [2, 3] | 3:2 |
| 3 | 2 | – (0, 3 seen) | [3] | – |
| 4 | 3 | 4 | [4] | 4:3 |
| 5 | 4 | – | [] | – |

Order: **0, 1, 2, 3, 4**. Node 3 is never queued twice, because it was marked when it was pushed.

**DFS (recursive)**

```
dfs(0) -> dfs(1)
  dfs(1) -> 0 seen -> dfs(3)
    dfs(3) -> 1 seen -> dfs(2)
      dfs(2) -> 0, 3 seen -> return
    dfs(3) -> dfs(4)
      dfs(4) -> 3 seen -> return
```

Order: **0, 1, 3, 2, 4**. It dives deep before it comes back.

---

## 6. Complexity

**Rule:** each node is processed once, plus the total cost of looking up neighbours across all nodes.

| Representation | Time | Why |
|---|---|---|
| Adjacency list | O(V + E) | each node once, and all neighbour loops together sum to E (2E undirected) |
| Adjacency matrix | O(V^2) | every row scan costs V |
| Grid R x C | O(R * C) | V = R*C, at most 4 edges per cell |
| Tree | O(n) | E = n - 1 |
| Backtracking DFS | O(2^n) / O(n!) | nodes are unmarked and revisited |

**Space**
- `visited`: O(V)
- BFS queue: up to the widest level, O(V) worst case
- DFS recursion stack: up to the deepest path, O(V) worst case. For a tree that's O(h): O(log n) balanced, O(n) skewed.

> A `while` loop with a `for` loop inside does **not** mean O(V * E). Count the total work: the inner loop runs E times **across the whole run**.

---

## 7. Which one? (problem signals)

| Signal in the problem | Use |
|---|---|
| "minimum steps / moves / shortest path", every move costs the same | **BFS** |
| "nearest", "level by level", "distance k" | **BFS** |
| Something spreading at the same time (rotting oranges, fire) | **Multi-source BFS** |
| "minimum operations to turn X into Y" | **BFS on states** |
| Count islands / components, flood fill | Either (DFS is shorter) |
| "all paths / all combinations / generate every..." | **DFS + backtracking** |
| Tree height, path sum, validate BST, LCA | **DFS** |
| Cycle detection, topological sort | DFS (3 colours) or BFS (Kahn's) |
| Edges with different weights | **Dijkstra** (0/1 weights -> 0-1 BFS with a deque) |

Two questions:
1. **Can I model this as nodes + edges?** Look for a grid, dependencies, states, or words that differ by one letter.
2. **Do I want the closest/shortest result (BFS), or do I need to explore/enumerate everything (DFS)?**

---

## 8. Common bugs

- [ ] Marking visited on **pop** in BFS, so the same node gets queued many times (TLE)
- [ ] Forgetting the reverse edge in an **undirected** graph
- [ ] `new Array(n).fill([])` in JS, where every slot shares **one** array. Use `Array.from({length: n}, () => [])`
- [ ] Grid: checking bounds **after** reading `g[r][c]` (index out of bounds)
- [ ] Recursion depth on large grids or skewed trees. Switch to iterative if you hit a stack overflow
- [ ] Not looping over **all** start nodes when the graph is disconnected (counting components)
- [ ] Using BFS for **weighted** shortest paths (that needs Dijkstra)

---

## 9. JS quick notes

```js
// Queue: avoid shift() (O(n)). Use a head pointer instead
const q = [src]; let head = 0;
while (head < q.length) { const u = q[head++]; /* ... */ }

// Adjacency list
const adj = Array.from({ length: n }, () => []);

// Visited for string / object nodes
const seen = new Set();
```

---

## 10. Practice order (LeetCode)

1. **Same template, three structures:** 102 (tree BFS) -> 1971 (graph BFS) -> 200 (grid DFS)
2. **Basics:** 733 Flood Fill, 104 Max Depth, 547 Number of Provinces (matrix)
3. **BFS shortest path:** 1091 Shortest Path in Binary Matrix, 994 Rotting Oranges, 752 Open the Lock, 127 Word Ladder
4. **DFS:** 133 Clone Graph, 417 Pacific Atlantic, 79 Word Search, 46 Permutations
5. **Tree -> graph:** 863 All Nodes Distance K
6. **Graph structure:** 207 Course Schedule, 210 Course Schedule II

> For every problem, **write the N-N-V row first**, then the template.
