---
title: Algorithms - Graphs
description: "Study notes on graph algorithms: undirected and directed graph representations, DFS and BFS, topological sort, strong components, minimum spanning trees (Kruskal, Prim) and shortest paths (Dijkstra, Bellman-Ford)."
date: 2024-03-01 09:00:00
lastmod: 2026-12-26
tags:
  - algorithms
  - graphs
categories: notes
keywords:
  - algorithms
  - graphs
---

## Undirected Graphs

### Some problems

- Path
- Shortest path
- Cycle
- Euler tour: A cycle that uses each edge exactly once.
- Hamilton tour: A cycle that uses each vertex exactly once
  - classical NP-complete problem.
- Connectivity
- MST
- Biconnectivity: A vertex whose removal disconnects the graph
- Planarity
- Graph isomorphism: Are two graphs identical?
  - No one knows so far. A longstanding open problem

### Representations

Real-world graphs tend to be **sparse** (huge number of vertices, small average vertex degree).

- Set-of-edges representation
  - inefficient
- Adjacency-matrix representation
  - space cost is prohibitive
- Adjacency-list array representation
  - GOOD

### Adjacency-list Data structure

- Space usage proportional to V + E
- Constant time to add an edge
- Time proportional to the degree of v to iterate through vertices adjacent to v

### Depth-first Search (DFS)

Typical applications:

- Find all vertices connected to a given source vertex
- Find a path between two vertices

Algorithm:

- Use recursion (a function-call stack) or an explicit stack.
- Mark each visited vertex (and keep track of edge taken to visit it)
- Return (retrace steps) when no unvisited options

The Java samples use the classes in [algs4.jar](https://algs4.cs.princeton.edu/code/algs4.jar).

```Java
import edu.princeton.cs.algs4.Graph;

public class DepthFirstPaths {
    private boolean[] marked;
    private int[] edgeTo;
    private int s;

    public DepthFirstPaths(Graph G, int s) {
        marked = new boolean[G.V()];
        edgeTo = new int[G.V()];
        this.s = s;
        dfs(G, s);
    }

    private void dfs(Graph G, int v) {
        marked[v] = true;
        for (int w : G.adj(v))
            if (!marked[w]) {
                edgeTo[w] = v;
                dfs(G, w);
            }
    }
}
```

Propositions:

1. DFS marks all vertices connected to s in time proportional to the sum of their degrees.
2. After DFS, can find vertices connected to s in constant time and can find a path to s in time proportional to its length.

### Breadth-first Search (BFS)

Typical applications:

- shortest path

Algorithm:

- Put s onto a queue, and mark s as visited
- Take the next vertex v from the queue and mark it
- Put onto the queue all unmarked vertices that are adjacent to v

```Java
import edu.princeton.cs.algs4.Graph;
import edu.princeton.cs.algs4.Queue;

public class BreadthFirstPaths {
    private boolean[] marked;
    private int[] edgeTo;

    public BreadthFirstPaths(Graph G, int s) {
        marked = new boolean[G.V()];
        edgeTo = new int[G.V()];
        bfs(G, s);
    }

    private void bfs(Graph G, int s) {
        Queue<Integer> q = new Queue<>();
        q.enqueue(s);
        marked[s] = true;
        while (!q.isEmpty()) {
            int v = q.dequeue();
            for (int w : G.adj(v)) {
                if (!marked[w]) {
                    q.enqueue(w);
                    marked[w] = true;
                    edgeTo[w] = v;
                }
            }
        }
    }
}
```

Proposition:

1. BFS computes shortest paths (fewest number of edges) from s to all other vertices in a graph in time proportional to E + V

### Applications of DFS

#### Connected components

The goal is to preprocess the graph to answer queries of the form _is v connected to w?_ in constant time.

The relation _is connected to_ is an equivalence relation:

- Reflexive: v is connected to v
- Symmetric: if v is connected to w, then w is connected to v
- Transitive: if v is connected to w and w is connected to x, then v is connected to x

```Java
import edu.princeton.cs.algs4.Graph;

public class CC {
    private boolean[] marked;
    private int[] id;
    private int count;

    public CC(Graph G) {
        marked = new boolean[G.V()];
        id = new int[G.V()];
        for (int v = 0; v < G.V(); v++) {
            if (!marked[v]) {
                dfs(G, v);
                count++;
            }
        }
    }

    // ...

    private void dfs(Graph G, int v) {
        marked[v] = true;
        id[v] = count;
        for (int w : G.adj(v)) {
            if (!marked[w]) {
                dfs(G, w);
            }
        }
    }
}
```

## Directed Graphs

> A directed graph (or digraph) is a set of vertices and a collection of directed edges. Each directed edge connects an ordered pair of vertices.

- _outdegree_: the number of edges going **from** it
- _indegree_: the number of edges going **into** it
- _directed path_: a sequence of vertices in which there is a (directed) edge pointing from each vertex in the sequence to its successor in the sequence
- _directed cycle_
- _simple cycle_: a cycle with no repeated edges or vertices

### Representations

Again, use [adjacency-lists representation](#adjacency-list-data-structure)

- Based on iterating over vertices pointing from v
- Real-world digraphs tend to be sparse

```Java
import edu.princeton.cs.algs4.Bag;

public class Digraph {
    private final int V;
    private final Bag<Integer>[] adj;

    @SuppressWarnings("unchecked")
    public Digraph(int V) {
        this.V = V;
        adj = (Bag<Integer>[]) new Bag[V];
        for (int v = 0; v < V; v++) {
            adj[v] = new Bag<Integer>();
        }
    }

    public int V() {
        return V;
    }

    public void addEdge(int v, int w) {
        adj[v].add(w);
    }

    public Iterable<Integer> adj(int v) {
        return adj[v];
    }
}
```

### Digraph search

Reachability problem: Find all vertices reachable from s along a directed path.

We can use [the same dfs method as for undirected graphs](#depth-first-search-dfs).

- Every undirected graph is a digraph with edges in both directions.
- DFS is a digraph algorithm.

Reachability applications:

- program control-flow analysis
  - Dead-code elimination
  - infinite-loop detection
- mark-sweep garbage collector

Other DFS problems:

- Path finding
- Topological sort
- Directed cycle detection

BFS problems:

- shortest path
- multiple-source shortest paths
- web crawler application

### Topological Sort

> Topological sort: Given a digraph, put the vertices in order such that all its directed edges point from a vertex earlier in the order to a vertex later in the order (or report impossible).

A digraph has a topological order **if and only if** it is a _directed acyclic graph_ (DAG).
Topological sort redraws DAG so all edges point upwards.

Use **DFS** again. It can be proved that reverse postorder of a DAG is a topological order.
(check P578 for the definition of Preorder/Postorder)

```Java
import edu.princeton.cs.algs4.Digraph;
import edu.princeton.cs.algs4.Stack;

public class DepthFirstOrder {
    private boolean[] marked;
    private Stack<Integer> reversePost;

    public DepthFirstOrder(Digraph G) {
        reversePost = new Stack<Integer>();
        marked = new boolean[G.V()];
        for (int v = 0; v < G.V(); v++) {
            if (!marked[v]) dfs(G, v);
        }
    }

    private void dfs(Digraph G, int v) {
        marked[v] = true;
        for (int w : G.adj(v)) {
            if (!marked[w]) dfs(G, w);
        }
        reversePost.push(v);
    }

    public Iterable<Integer> reversePost() {
        return reversePost;
    }
}
```

#### Directed cycle detection

To find out if a given digraph is a DAG, we can try to find a directed cycle in the digraph.
Use DFS and a stack to track the cycle.

Some very typical applications of directed cycle detection and topological sort:
(A directed cycle means the problem is infeasible)

- job scheduling
- course schedule
- inheritance
- spreadsheet
  - vertex: cell
  - edge: formula
- symbolic links

### Strong components

Vertices v and w are **strongly connected** if there is both a directed path from v to w and a directed path from w to v.
Strong connectivity is an equivalence relation.

#### Kosaraju-Sharir Algorithm

Kosaraju-Sharir is easy to implement but difficult to understand. It runs DFS twice:

- Given a digraph G, run DFS to compute the topological order of its reverse Gᴿ
- Run DFS on G in the order given by first DFS

[https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/KosarajuSharirSCC.java.html](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/KosarajuSharirSCC.java.html)

```Java
import edu.princeton.cs.algs4.DepthFirstOrder;
import edu.princeton.cs.algs4.Digraph;

public class KosarajuSharirSCC {
    private boolean[] marked;     // marked[v] = has vertex v been visited?
    private int[] id;             // id[v] = id of strong component containing v
    private int count;            // number of strongly-connected components

    /**
     * Computes the strong components of the digraph {@code G}.
     * @param G the digraph
     */
    public KosarajuSharirSCC(Digraph G) {

        // compute reverse postorder of reverse graph
        DepthFirstOrder dfs = new DepthFirstOrder(G.reverse());

        // run DFS on G, using reverse postorder to guide calculation
        marked = new boolean[G.V()];
        id = new int[G.V()];
        for (int v : dfs.reversePost()) {
            if (!marked[v]) {
                dfs(G, v);
                count++;
            }
        }
    }

    // DFS on graph G
    private void dfs(Digraph G, int v) {
        marked[v] = true;
        id[v] = count;
        for (int w : G.adj(v)) {
            if (!marked[w]) dfs(G, w);
        }
    }

    // ...
}
```

## Minimum Spanning Trees

An edge-weighted graph is a graph where we associate weights or costs with each edge.
A spanning tree of an undirected edge-weighted graph G is a subgraph T that is both **a tree (connected and acyclic)** and **spanning (includes all of the vertices)**.
Given a (connected) undirected edge-weighted graph G with V vertices and E edges, the MST of it must have **V - 1** edges.
If the graph is not connected, we compute minimum spanning forest (MST of each component).

- A _cut_ in a graph is a partition of its vertices into two (nonempty) sets
- A _crossing edge_ connects a vertex in one set with a vertex in the other.
- Cut property: Given any cut, the crossing edge of min weight is in the MST.

### Edge-weighted Graph Data Type

Edge:
[https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/Edge.java.html](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/Edge.java.html)

EdgeWeightedGraph:
[https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/EdgeWeightedGraph.java.html](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/EdgeWeightedGraph.java.html)

### **Greedy MST Algorithm:**

- Start with all edges colored gray.
- Find cut with no black crossing edges; color its min-weight edge black.
- Repeat until V-1 edges are colored black.

### Implementation 1: Kruskal's algorithm

For edges in ascending order of weight:

- Add next edge to Tree unless doing so would create a cycle.

To efficiently solve this problem, use union-find:

1. use a priority queue to maintain all the edges in E
2. union-find data structure:
   - maintain a set for each connected component in T.
   - if v and w are in the same set, then adding v->w would create a cycle
   - to add v->w to T, merge sets containing v and w.

### Implementation 2: Prim's algorithm

- Start with vertex 0 and greedily grow tree T.
- Add to T the min weight edge with exactly one endpoint in T.
- Repeat until V - 1 edges.

The key to solve this problem is how do we find the crossing edge of minimal weight efficiently.

A lazy solution (in time proportional to E log E, fair enough):

1. Maintain a PQ of edges with (at least) one endpoint in T
   - Key = edge, priority = weight
2. Delete-min to determine next edge e = v->w to add to T
3. Disregard if both endpoints v and w are marked (both in T)
4. Otherwise, let w be the unmarked vertex (not in T)
   - add to PQ any edge incident to w (assuming other endpoint not in T)
   - add e to T and mark w

An eager solution (in time proportional to E log V, better):

1. Maintain a PQ of vertices connected by an edge to T, where priority of v = weight of shortest edge connecting v to T
2. Delete min vertex v and add its associated edge e = v->w to T
3. Update PQ by considering all edges e = v->x incident to v
   - ignore if x is already in T
   - add x to PQ if not already on it
   - decrease priority of x if v->x becomes shortest edge connecting x to T

This solution uses an [indexed priority queue](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/IndexMinPQ.java.html) data structure.

## Shortest Paths

**Some variants:**

- Which vertices?
  - Single source
  - Source-sink
  - All pairs
- Edge weights
  - Nonnegative weights
  - Euclidean weights
  - Arbitrary weights
- Cycles?
  - No directed cycles
  - No negative cycles

### Edge-weighted digraph data structure

Weighted directed edge:
[https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/DirectedEdge.java.html](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/DirectedEdge.java.html)

Edge-weighted digraph:
[https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/EdgeWeightedDigraph.java.html](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/EdgeWeightedDigraph.java.html)

Use adjacency-lists implementation same as [EdgeWeightedGraph](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/EdgeWeightedGraph.java.html)

### Generic Single-source Shortest paths

Our goal is to find the shortest path from s to every other vertex. As a result, what we find will be the **shortest-paths tree (SPT)** for source s.

#### Relax edge e = v->w

- distTo[v] is length of shortest known path from s to v
- distTo[w] is length of shortest known path from s to w
- edgeTo[w] is last edge on shortest known path from s to w
- if e = v->w gives shorter path to w through v, update both distTo[w] and edgeTo[w]

```Java
import edu.princeton.cs.algs4.DirectedEdge;

public class Relaxation {
    private final double[] distTo;
    private final DirectedEdge[] edgeTo;

    public Relaxation(int V, int s) {
        distTo = new double[V];
        edgeTo = new DirectedEdge[V];
        for (int v = 0; v < V; v++) {
            distTo[v] = Double.POSITIVE_INFINITY;
        }
        distTo[s] = 0.0;
    }

    public void relax(DirectedEdge e) {
        int v = e.from(), w = e.to();
        if (distTo[w] > distTo[v] + e.weight()) {
            distTo[w] = distTo[v] + e.weight();
            edgeTo[w] = e;
        }
    }
}
```

#### Optimality conditions

Given an edge-weighted digraph G, distTo[] are the shortest path distances from s **iff**:

- distTo[s] = 0
- For each vertex v, distTo[v] is the length of some path from s to v.
- For each edge e = v->w, distTo[w] <= distTo[v] + e.weight()

#### Generic algorithm

```
Generic algorithm (to compute SPT from s) {
    Initialize distTo[s] = 0 and distTo[v] = ∞

    Repeat until optimality conditions are satisfied:
        - Relax any edge
}
```

Efficient implementations:

- Nonnegative weights: [Dijkstra's algorithm](#implement-1-dijkstras-algorithm)
- No directed cycles (DAGs): [Topological sort algorithm](#implement-2-topological-sort-algorithm)
- No negative cycles: [Bellman-Ford](#implement-3-bellman-ford-algorithm)

### Implement 1: Dijkstra's algorithm

When no negative weight exists, we can use Dijkstra's algorithm.

- Consider vertices in increasing order of distance from s (non-tree vertex with the lowest distTo[] value)
- add vertex to tree and relax all edges pointing from that vertex

```Java
import edu.princeton.cs.algs4.DirectedEdge;
import edu.princeton.cs.algs4.EdgeWeightedDigraph;
import edu.princeton.cs.algs4.IndexMinPQ;

public class DijkstraSP {
    private DirectedEdge[] edgeTo;
    private double[] distTo;
    private IndexMinPQ<Double> pq;

    public DijkstraSP(EdgeWeightedDigraph G, int s) {
        edgeTo = new DirectedEdge[G.V()];
        distTo = new double[G.V()];
        pq = new IndexMinPQ<Double>(G.V());

        for (int v = 0; v < G.V(); v++) {
            distTo[v] = Double.POSITIVE_INFINITY;
        }
        distTo[s] = 0;

        pq.insert(s, 0.0);
        while (!pq.isEmpty()) {
            int v = pq.delMin();
            for (DirectedEdge e : G.adj(v)) {
                relax(e);
            }
        }
    }

    private void relax(DirectedEdge e) {
        int v = e.from(), w = e.to();
        if (distTo[w] > distTo[v] + e.weight()) {
            distTo[w] = distTo[v] + e.weight();
            edgeTo[w] = e;
            if (pq.contains(w)) pq.decreaseKey(w, distTo[w]);
            else pq.insert(w, distTo[w]);
        }
    }
}
```

**Compare to Prim's algorithm:**

- Both are computing a graph's spanning tree
- Prim's algorithm chooses the closest vertex to tree as next vertex, while Dijkstra's algorithm chooses the closest vertex to the source

### Implement 2: Topological sort algorithm

When the graph is a DAG, we can consider vertices in topological order and do relaxing.

```Java
import edu.princeton.cs.algs4.DirectedEdge;
import edu.princeton.cs.algs4.EdgeWeightedDigraph;
import edu.princeton.cs.algs4.Topological;

public class AcyclicSP {
    private final double[] distTo;
    private final DirectedEdge[] edgeTo;

    public AcyclicSP(EdgeWeightedDigraph G, int s) {
        distTo = new double[G.V()];
        edgeTo = new DirectedEdge[G.V()];
        for (int v = 0; v < G.V(); v++) {
            distTo[v] = Double.POSITIVE_INFINITY;
        }
        distTo[s] = 0.0;

        Topological topological = new Topological(G);
        for (int v : topological.order()) {
            for (DirectedEdge e : G.adj(v)) {
                relax(e);
            }
        }
    }

    private void relax(DirectedEdge e) {
        int v = e.from(), w = e.to();
        if (distTo[w] > distTo[v] + e.weight()) {
            distTo[w] = distTo[v] + e.weight();
            edgeTo[w] = e;
        }
    }
}
```

**[Seam carving](https://en.wikipedia.org/wiki/Seam_carving)**: Resize an image without distortion.

**Longest paths**:

- Formulate as a shortest paths problem in edge-weighted DAGs
  - Negate all weights
  - Find shortest paths
  - Negate weights in result
- Application: Parallel job scheduling ([Critical path method, CPM](https://ja.wikipedia.org/wiki/%E3%82%AF%E3%83%AA%E3%83%86%E3%82%A3%E3%82%AB%E3%83%AB%E3%83%91%E3%82%B9%E6%B3%95)).

### Implement 3: Bellman-Ford algorithm

> An SPT exists iff there are no negative cycles (directed cycles whose sum of edge weights is negative).

When we want to find shortest paths with negative weights, Dijkstra's algorithm doesn't work.
We can use Bellman-Ford algorithm as long as there is no negative cycle in the graph.
(Bellman-Ford algorithm is a dynamic programming algorithm)

- Initialize distTo[s] = 0 and distTo[v] = ∞
- Maintain a queue and repeat until the queue is empty or a negative cycle is found:
  - Pop vertex v from q
  - Relax each edge pointing from v to any vertex w:
    - if distTo[w] can be decreased, update distTo[w] and add w to the queue

```Java
import edu.princeton.cs.algs4.DirectedEdge;
import edu.princeton.cs.algs4.EdgeWeightedDigraph;
import edu.princeton.cs.algs4.EdgeWeightedDirectedCycle;
import edu.princeton.cs.algs4.Queue;

public class BellmanFordSP {
    private double[] distTo;
    private DirectedEdge[] edgeTo;
    private boolean[] onQueue;
    private Queue<Integer> queue;
    private int cost;
    private Iterable<DirectedEdge> cycle;

    public BellmanFordSP(EdgeWeightedDigraph G, int s) {
        distTo  = new double[G.V()];
        edgeTo  = new DirectedEdge[G.V()];
        onQueue = new boolean[G.V()];
        for (int v = 0; v < G.V(); v++)
            distTo[v] = Double.POSITIVE_INFINITY;
        distTo[s] = 0.0;

        // Bellman-Ford algorithm
        queue = new Queue<Integer>();
        queue.enqueue(s);
        onQueue[s] = true;
        while (!queue.isEmpty() && !hasNegativeCycle()) {
            int v = queue.dequeue();
            onQueue[v] = false;
            relax(G, v);
        }
    }

    private void relax(EdgeWeightedDigraph G, int v) {
        for (DirectedEdge e : G.adj(v)) {
            int w = e.to();
            if (distTo[w] > distTo[v] + e.weight()) {
                distTo[w] = distTo[v] + e.weight();
                edgeTo[w] = e;
                if (!onQueue[w]) {
                    queue.enqueue(w);
                    onQueue[w] = true;
                }
            }
            if (++cost % G.V() == 0) {
                findNegativeCycle();
                if (hasNegativeCycle()) return;  // found a negative cycle
            }
        }
    }

    public boolean hasNegativeCycle() {
        return cycle != null;
    }

    // look for a cycle among the edges in edgeTo[]
    private void findNegativeCycle() {
        EdgeWeightedDigraph spt = new EdgeWeightedDigraph(edgeTo.length);
        for (DirectedEdge e : edgeTo)
            if (e != null) spt.addEdge(e);
        cycle = new EdgeWeightedDirectedCycle(spt).cycle();
    }
}
```

Bellman-Ford algorithm can also be used for finding a negative cycle.

Negative cycle application: arbitrage detection.
