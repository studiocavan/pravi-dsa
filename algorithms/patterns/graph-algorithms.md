# Graph Algorithms Pattern

## When to Use

Use graph algorithms when dealing with **relationships between entities** or **networked data**.

### Key Indicators:
- Problems involving nodes and edges
- Relationships between objects
- Network traversal or pathfinding
- Dependency resolution
- Connected components
- Keywords: "network", "path", "connected", "dependencies", "route"

## Core Graph Algorithms

1. **DFS (Depth-First Search)** - Explore as far as possible before backtracking
2. **BFS (Breadth-First Search)** - Explore level by level
3. **Union Find (Disjoint Set)** - Track connected components
4. **Dijkstra's Algorithm** - Shortest path in weighted graphs
5. **Topological Sort** - Order nodes with dependencies
6. **Minimum Spanning Tree** - Kruskal's and Prim's algorithms

## Graph Representations

### 1. Adjacency List (Most Common)
```python
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}
```

### 2. Adjacency Matrix
```python
graph = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
]
```

### 3. Edge List
```python
edges = [(0, 1), (0, 2), (1, 3), (2, 3)]
```

## Template Code

### Python

```python
from collections import deque, defaultdict
import heapq

# ============================================
# 1. DEPTH-FIRST SEARCH (DFS)
# ============================================

def dfs_recursive(graph, node, visited):
    """
    DFS using recursion
    Time: O(V + E), Space: O(V)
    """
    if node in visited:
        return

    visited.add(node)
    # Process node
    print(node)

    for neighbor in graph[node]:
        dfs_recursive(graph, neighbor, visited)


def dfs_iterative(graph, start):
    """
    DFS using stack
    Time: O(V + E), Space: O(V)
    """
    visited = set()
    stack = [start]

    while stack:
        node = stack.pop()

        if node in visited:
            continue

        visited.add(node)
        # Process node
        print(node)

        # Add neighbors in reverse order for consistent ordering
        for neighbor in reversed(graph[node]):
            if neighbor not in visited:
                stack.append(neighbor)

    return visited


# DFS Applications

def has_cycle_undirected(graph, n):
    """
    Detect cycle in undirected graph using DFS
    """
    visited = set()

    def dfs(node, parent):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                # Visited neighbor that's not parent = cycle
                return True

        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True

    return False


def has_cycle_directed(graph, n):
    """
    Detect cycle in directed graph using DFS
    """
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n

    def dfs(node):
        if color[node] == GRAY:  # Back edge = cycle
            return True
        if color[node] == BLACK:  # Already processed
            return False

        color[node] = GRAY  # Mark as processing

        for neighbor in graph[node]:
            if dfs(neighbor):
                return True

        color[node] = BLACK  # Mark as processed
        return False

    for node in range(n):
        if color[node] == WHITE:
            if dfs(node):
                return True

    return False


# ============================================
# 2. BREADTH-FIRST SEARCH (BFS)
# ============================================

def bfs(graph, start):
    """
    BFS for shortest path in unweighted graph
    Time: O(V + E), Space: O(V)
    """
    visited = set([start])
    queue = deque([start])
    distance = {start: 0}

    while queue:
        node = queue.popleft()
        # Process node
        print(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
                distance[neighbor] = distance[node] + 1

    return distance


def bfs_shortest_path(graph, start, end):
    """
    Find shortest path from start to end
    Returns path as list
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        node, path = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in visited:
                new_path = path + [neighbor]

                if neighbor == end:
                    return new_path

                visited.add(neighbor)
                queue.append((neighbor, new_path))

    return None  # No path found


# ============================================
# 3. UNION FIND (DISJOINT SET)
# ============================================

class UnionFind:
    """
    Union Find with path compression and union by rank
    Time: O(α(n)) ≈ O(1) amortized
    """
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n  # Number of components

    def find(self, x):
        """Find with path compression"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        """Union by rank"""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False  # Already connected

        # Union by rank
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.count -= 1
        return True

    def connected(self, x, y):
        """Check if x and y are in same component"""
        return self.find(x) == self.find(y)


# Union Find Application: Number of Connected Components
def count_components(n, edges):
    """
    Count connected components using Union Find
    """
    uf = UnionFind(n)

    for x, y in edges:
        uf.union(x, y)

    return uf.count


# ============================================
# 4. DIJKSTRA'S ALGORITHM
# ============================================

def dijkstra(graph, start, n):
    """
    Shortest path in weighted graph (non-negative weights)
    Time: O((V + E) log V) with min heap
    Space: O(V)

    graph: dict of node -> [(neighbor, weight), ...]
    """
    distances = [float('inf')] * n
    distances[start] = 0

    # Min heap: (distance, node)
    heap = [(0, start)]

    while heap:
        curr_dist, node = heapq.heappop(heap)

        # Skip if we've already found a better path
        if curr_dist > distances[node]:
            continue

        for neighbor, weight in graph[node]:
            distance = curr_dist + weight

            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(heap, (distance, neighbor))

    return distances


# ============================================
# 5. TOPOLOGICAL SORT
# ============================================

def topological_sort_dfs(graph, n):
    """
    Topological sort using DFS
    Time: O(V + E), Space: O(V)
    """
    visited = set()
    stack = []

    def dfs(node):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

        stack.append(node)

    for node in range(n):
        if node not in visited:
            dfs(node)

    return stack[::-1]  # Reverse to get correct order


def topological_sort_bfs(graph, n):
    """
    Topological sort using Kahn's algorithm (BFS)
    Also detects cycles
    """
    # Calculate in-degrees
    in_degree = [0] * n
    for node in range(n):
        for neighbor in graph[node]:
            in_degree[neighbor] += 1

    # Start with nodes that have no dependencies
    queue = deque([i for i in range(n) if in_degree[i] == 0])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # If result doesn't contain all nodes, there's a cycle
    return result if len(result) == n else None


# ============================================
# 6. MINIMUM SPANNING TREE (Kruskal's)
# ============================================

def kruskal_mst(n, edges):
    """
    Find Minimum Spanning Tree using Kruskal's algorithm
    Time: O(E log E)

    edges: list of (weight, u, v)
    """
    uf = UnionFind(n)
    edges.sort()  # Sort by weight

    mst = []
    total_weight = 0

    for weight, u, v in edges:
        if uf.union(u, v):
            mst.append((u, v, weight))
            total_weight += weight

            if len(mst) == n - 1:
                break

    return mst, total_weight


# ============================================
# EXAMPLE PROBLEMS
# ============================================

# Example 1: Number of Islands (DFS)
def num_islands(grid):
    """
    Count islands in 2D grid using DFS
    """
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = set()
    count = 0

    def dfs(r, c):
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            (r, c) in visited or grid[r][c] == '0'):
            return

        visited.add((r, c))

        # Visit all 4 directions
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r, c) not in visited:
                dfs(r, c)
                count += 1

    return count


# Example 2: Course Schedule (Cycle Detection + Topological Sort)
def can_finish(num_courses, prerequisites):
    """
    Determine if can finish all courses (no cycle)
    """
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[prereq].append(course)

    result = topological_sort_bfs(graph, num_courses)
    return result is not None


# Example 3: Network Delay Time (Dijkstra)
def network_delay_time(times, n, k):
    """
    Time for signal to reach all nodes
    times: [(u, v, weight)]
    """
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    distances = dijkstra(graph, k, n + 1)

    max_dist = max(distances[1:])  # Nodes are 1-indexed
    return max_dist if max_dist != float('inf') else -1
```

### Java

```java
import java.util.*;

public class GraphAlgorithms {

    // DFS Recursive
    public void dfsRecursive(Map<Integer, List<Integer>> graph,
                            int node, Set<Integer> visited) {
        if (visited.contains(node)) return;

        visited.add(node);
        System.out.println(node);

        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            dfsRecursive(graph, neighbor, visited);
        }
    }

    // BFS
    public Map<Integer, Integer> bfs(Map<Integer, List<Integer>> graph, int start) {
        Set<Integer> visited = new HashSet<>();
        Queue<Integer> queue = new LinkedList<>();
        Map<Integer, Integer> distance = new HashMap<>();

        visited.add(start);
        queue.offer(start);
        distance.put(start, 0);

        while (!queue.isEmpty()) {
            int node = queue.poll();

            for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
                if (!visited.contains(neighbor)) {
                    visited.add(neighbor);
                    queue.offer(neighbor);
                    distance.put(neighbor, distance.get(node) + 1);
                }
            }
        }

        return distance;
    }

    // Union Find
    class UnionFind {
        private int[] parent;
        private int[] rank;
        private int count;

        public UnionFind(int n) {
            parent = new int[n];
            rank = new int[n];
            count = n;

            for (int i = 0; i < n; i++) {
                parent[i] = i;
            }
        }

        public int find(int x) {
            if (parent[x] != x) {
                parent[x] = find(parent[x]);
            }
            return parent[x];
        }

        public boolean union(int x, int y) {
            int rootX = find(x);
            int rootY = find(y);

            if (rootX == rootY) return false;

            if (rank[rootX] < rank[rootY]) {
                parent[rootX] = rootY;
            } else if (rank[rootX] > rank[rootY]) {
                parent[rootY] = rootX;
            } else {
                parent[rootY] = rootX;
                rank[rootX]++;
            }

            count--;
            return true;
        }

        public boolean connected(int x, int y) {
            return find(x) == find(y);
        }

        public int getCount() {
            return count;
        }
    }

    // Dijkstra's Algorithm
    public int[] dijkstra(Map<Integer, List<int[]>> graph, int start, int n) {
        int[] distances = new int[n];
        Arrays.fill(distances, Integer.MAX_VALUE);
        distances[start] = 0;

        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        heap.offer(new int[]{0, start});

        while (!heap.isEmpty()) {
            int[] curr = heap.poll();
            int currDist = curr[0];
            int node = curr[1];

            if (currDist > distances[node]) continue;

            for (int[] edge : graph.getOrDefault(node, new ArrayList<>())) {
                int neighbor = edge[0];
                int weight = edge[1];
                int distance = currDist + weight;

                if (distance < distances[neighbor]) {
                    distances[neighbor] = distance;
                    heap.offer(new int[]{distance, neighbor});
                }
            }
        }

        return distances;
    }

    // Topological Sort (Kahn's Algorithm)
    public List<Integer> topologicalSort(Map<Integer, List<Integer>> graph, int n) {
        int[] inDegree = new int[n];

        for (int node = 0; node < n; node++) {
            for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
                inDegree[neighbor]++;
            }
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < n; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        List<Integer> result = new ArrayList<>();

        while (!queue.isEmpty()) {
            int node = queue.poll();
            result.add(node);

            for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) {
                    queue.offer(neighbor);
                }
            }
        }

        return result.size() == n ? result : null;
    }
}
```

### Kotlin

```kotlin
import java.util.*

// DFS Recursive
fun dfsRecursive(
    graph: Map<Int, List<Int>>,
    node: Int,
    visited: MutableSet<Int> = mutableSetOf()
) {
    if (node in visited) return

    visited.add(node)
    println(node)

    graph[node]?.forEach { neighbor ->
        dfsRecursive(graph, neighbor, visited)
    }
}

// BFS
fun bfs(graph: Map<Int, List<Int>>, start: Int): Map<Int, Int> {
    val visited = mutableSetOf(start)
    val queue: Queue<Int> = LinkedList()
    val distance = mutableMapOf(start to 0)

    queue.offer(start)

    while (queue.isNotEmpty()) {
        val node = queue.poll()

        graph[node]?.forEach { neighbor ->
            if (neighbor !in visited) {
                visited.add(neighbor)
                queue.offer(neighbor)
                distance[neighbor] = distance[node]!! + 1
            }
        }
    }

    return distance
}

// Union Find
class UnionFind(n: Int) {
    private val parent = IntArray(n) { it }
    private val rank = IntArray(n)
    var count = n
        private set

    fun find(x: Int): Int {
        if (parent[x] != x) {
            parent[x] = find(parent[x])
        }
        return parent[x]
    }

    fun union(x: Int, y: Int): Boolean {
        val rootX = find(x)
        val rootY = find(y)

        if (rootX == rootY) return false

        when {
            rank[rootX] < rank[rootY] -> parent[rootX] = rootY
            rank[rootX] > rank[rootY] -> parent[rootY] = rootX
            else -> {
                parent[rootY] = rootX
                rank[rootX]++
            }
        }

        count--
        return true
    }

    fun connected(x: Int, y: Int) = find(x) == find(y)
}

// Dijkstra's Algorithm
fun dijkstra(graph: Map<Int, List<Pair<Int, Int>>>, start: Int, n: Int): IntArray {
    val distances = IntArray(n) { Int.MAX_VALUE }
    distances[start] = 0

    val heap = PriorityQueue<Pair<Int, Int>>(compareBy { it.first })
    heap.offer(0 to start)

    while (heap.isNotEmpty()) {
        val (currDist, node) = heap.poll()

        if (currDist > distances[node]) continue

        graph[node]?.forEach { (neighbor, weight) ->
            val distance = currDist + weight

            if (distance < distances[neighbor]) {
                distances[neighbor] = distance
                heap.offer(distance to neighbor)
            }
        }
    }

    return distances
}

// Topological Sort (Kahn's Algorithm)
fun topologicalSort(graph: Map<Int, List<Int>>, n: Int): List<Int>? {
    val inDegree = IntArray(n)

    for (node in 0 until n) {
        graph[node]?.forEach { neighbor ->
            inDegree[neighbor]++
        }
    }

    val queue: Queue<Int> = LinkedList()
    for (i in 0 until n) {
        if (inDegree[i] == 0) {
            queue.offer(i)
        }
    }

    val result = mutableListOf<Int>()

    while (queue.isNotEmpty()) {
        val node = queue.poll()
        result.add(node)

        graph[node]?.forEach { neighbor ->
            inDegree[neighbor]--
            if (inDegree[neighbor] == 0) {
                queue.offer(neighbor)
            }
        }
    }

    return if (result.size == n) result else null
}
```

## Algorithm Selection Guide

| Problem Type | Algorithm | Time Complexity |
|-------------|-----------|----------------|
| Any traversal | DFS or BFS | O(V + E) |
| Shortest path (unweighted) | BFS | O(V + E) |
| Shortest path (weighted) | Dijkstra | O((V+E) log V) |
| Shortest path (negative weights) | Bellman-Ford | O(VE) |
| All pairs shortest path | Floyd-Warshall | O(V³) |
| Detect cycle | DFS | O(V + E) |
| Connected components | DFS/BFS/Union Find | O(V + E) or O(α(n)) |
| Topological ordering | DFS or Kahn's | O(V + E) |
| Minimum Spanning Tree | Kruskal's or Prim's | O(E log E) or O(E log V) |

## Practice Problems

### Easy
1. Number of Islands
2. Clone Graph
3. Find if Path Exists in Graph
4. All Paths From Source to Target

### Medium
5. Course Schedule (I & II)
6. Number of Connected Components
7. Pacific Atlantic Water Flow
8. Network Delay Time
9. Cheapest Flights Within K Stops
10. Redundant Connection
11. Graph Valid Tree
12. Word Ladder

### Hard
13. Alien Dictionary
14. Critical Connections in Network
15. Minimum Cost to Connect All Points
16. Reconstruct Itinerary
17. Shortest Path Visiting All Nodes

## Key Insights for Senior Engineers

1. **Algorithm Choice**: Understand trade-offs between different algorithms
2. **Graph Representation**: Choose appropriate representation (list vs matrix)
3. **Optimization**: Know when to use Union Find vs DFS/BFS
4. **Space Complexity**: Iterative DFS uses O(V) space vs recursive O(h) call stack
5. **Edge Cases**:
   - Disconnected graphs
   - Self-loops
   - Directed vs undirected
   - Negative weight cycles

## Common Patterns

1. **Island Problems**: Use DFS/BFS on 2D grid
2. **Course Schedule**: Topological sort + cycle detection
3. **Connected Components**: Union Find or DFS
4. **Shortest Path**: BFS (unweighted) or Dijkstra (weighted)
5. **Dependency Resolution**: Topological sort

## Real-World Applications

- Social networks (friend recommendations, influence)
- Maps and navigation (shortest routes)
- Network routing (internet protocols)
- Dependency resolution (package managers, build systems)
- Recommendation systems
- Circuit design
- Resource allocation
