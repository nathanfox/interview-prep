# Trees & Graphs

Tree and graph traversals are fundamental. Know DFS, BFS, and when to use each.

## Tree Basics

### Binary Tree Node

```csharp
public class TreeNode
{
    public int Val { get; set; }
    public TreeNode Left { get; set; }
    public TreeNode Right { get; set; }

    public TreeNode(int val = 0, TreeNode left = null, TreeNode right = null)
    {
        Val = val;
        Left = left;
        Right = right;
    }
}
```

### Tree Terminology

- **Root**: Top node (no parent)
- **Leaf**: Node with no children
- **Height**: Longest path from node to a leaf
- **Depth**: Distance from root to node
- **Binary Tree**: Each node has at most 2 children
- **Binary Search Tree (BST)**: Left < Node < Right for all nodes
- **Balanced Tree**: Height is O(log n)

---

## Tree Traversals (DFS)

### Preorder: Node → Left → Right

```csharp
// Preorder Traversal - Recursive
// Problem: Visit all nodes in order: current node, then left subtree, then right subtree.
// Example: Tree:     1
//                   / \
//                  2   3
//         Preorder([1,2,3]) → [1,2,3]
// Example: Tree:     1
//                   / \
//                  2   3
//                 / \
//                4   5
//         Preorder → [1,2,4,5,3]
void Preorder(TreeNode node, List<int> result)
{
    if (node == null) return;  // Base case: empty tree

    result.Add(node.Val);        // 1. Process current node first
    Preorder(node.Left, result); // 2. Then traverse left subtree
    Preorder(node.Right, result);// 3. Then traverse right subtree
}

// Preorder Traversal - Iterative with Stack
// Same traversal order, but uses explicit stack instead of recursion
List<int> PreorderIterative(TreeNode root)
{
    var result = new List<int>();
    if (root == null) return result;

    var stack = new Stack<TreeNode>();
    stack.Push(root);

    while (stack.Count > 0)
    {
        var node = stack.Pop();
        result.Add(node.Val);  // Process node when popping

        // Push right first so left is processed first (LIFO)
        if (node.Right != null) stack.Push(node.Right);
        if (node.Left != null) stack.Push(node.Left);
    }

    return result;
}
```

**Use cases**: Copy tree, serialize tree, prefix expressions

### Inorder: Left → Node → Right

```csharp
// Inorder Traversal - Recursive
// Problem: Visit all nodes in order: left subtree, then current node, then right subtree.
// Key insight: For a BST, inorder gives nodes in SORTED order!
// Example: BST:      4
//                   / \
//                  2   6
//                 / \ / \
//                1  3 5  7
//         Inorder → [1,2,3,4,5,6,7] (sorted!)
void Inorder(TreeNode node, List<int> result)
{
    if (node == null) return;  // Base case

    Inorder(node.Left, result);  // 1. Traverse left subtree first
    result.Add(node.Val);        // 2. Process current node
    Inorder(node.Right, result); // 3. Traverse right subtree last
}

// Inorder Traversal - Iterative with Stack
// Trickier than preorder because we can't process node immediately
List<int> InorderIterative(TreeNode root)
{
    var result = new List<int>();
    var stack = new Stack<TreeNode>();
    var current = root;

    while (current != null || stack.Count > 0)
    {
        // Go left as far as possible, pushing nodes onto stack
        while (current != null)
        {
            stack.Push(current);
            current = current.Left;
        }

        // Pop and process the leftmost unprocessed node
        current = stack.Pop();
        result.Add(current.Val);

        // Move to right subtree (will go left from there)
        current = current.Right;
    }

    return result;
}
```

**Use cases**: BST gives sorted order, infix expressions

### Postorder: Left → Right → Node

```csharp
// Postorder Traversal - Recursive
// Problem: Visit all nodes in order: left subtree, right subtree, then current node.
// Current node is processed LAST (after all descendants)
// Example: Tree:     1
//                   / \
//                  2   3
//                 / \
//                4   5
//         Postorder → [4,5,2,3,1] (root 1 is last)
void Postorder(TreeNode node, List<int> result)
{
    if (node == null) return;  // Base case

    Postorder(node.Left, result);  // 1. Traverse left subtree
    Postorder(node.Right, result); // 2. Traverse right subtree
    result.Add(node.Val);          // 3. Process current node LAST
}

// Postorder Traversal - Iterative (trickier than other traversals)
// Trick: Do reverse-preorder (Node→Right→Left) and reverse the result
List<int> PostorderIterative(TreeNode root)
{
    var result = new LinkedList<int>();  // LinkedList for O(1) AddFirst
    if (root == null) return result.ToList();

    var stack = new Stack<TreeNode>();
    stack.Push(root);

    while (stack.Count > 0)
    {
        var node = stack.Pop();
        result.AddFirst(node.Val);  // Add to FRONT (reverses order)

        // Push left first (opposite of preorder)
        // So right is processed first, then left, then node (via AddFirst)
        if (node.Left != null) stack.Push(node.Left);
        if (node.Right != null) stack.Push(node.Right);
    }

    return result.ToList();
}
```

**Use cases**: Delete tree, postfix expressions, calculate size/height

---

## Level-Order Traversal (BFS)

Process nodes level by level using a queue.

```csharp
// Level-Order Traversal (BFS)
// Problem: Return values grouped by level, top to bottom, left to right.
// Example: Tree:     3
//                   / \
//                  9  20
//                    /  \
//                   15   7
//         LevelOrder → [[3], [9,20], [15,7]]
List<List<int>> LevelOrder(TreeNode root)
{
    var result = new List<List<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0)
    {
        int levelSize = queue.Count;  // Snapshot: nodes at current level
        var level = new List<int>();

        // Process all nodes at current level
        for (int i = 0; i < levelSize; i++)
        {
            var node = queue.Dequeue();
            level.Add(node.Val);

            // Enqueue children for next level
            if (node.Left != null) queue.Enqueue(node.Left);
            if (node.Right != null) queue.Enqueue(node.Right);
        }

        result.Add(level);
    }

    return result;
}
```

**Use cases**: Level-by-level processing, find minimum depth, zigzag traversal

---

## Common Tree Problems

### Maximum Depth

```csharp
// Maximum Depth of Binary Tree
// Problem: Find the longest path from root to any leaf (number of nodes).
// Example: Tree:     3
//                   / \
//                  9  20
//                    /  \
//                   15   7
//         MaxDepth → 3 (path: 3→20→15 or 3→20→7)
// Example: MaxDepth(null) → 0
// Example: MaxDepth(single node) → 1
int MaxDepth(TreeNode root)
{
    if (root == null) return 0;  // Base case: empty tree has depth 0

    // Depth = 1 (this node) + max depth of deeper subtree
    return 1 + Math.Max(MaxDepth(root.Left), MaxDepth(root.Right));
}
```

### Validate BST

```csharp
// Validate Binary Search Tree
// Problem: Is this a valid BST? (left < node < right for ALL nodes)
// Common mistake: Only checking immediate children isn't enough!
// Example: Tree:     5
//                   / \
//                  1   4    ← Invalid! 4 < 5 but 4 is in right subtree
//                     / \
//                    3   6
//         IsValidBST → false (3 < 5, so 3 can't be in right subtree)
// Example: Tree:     2
//                   / \
//                  1   3
//         IsValidBST → true
bool IsValidBST(TreeNode root)
{
    return Validate(root, long.MinValue, long.MaxValue);
}

// Helper: each node must be within (min, max) exclusive range
bool Validate(TreeNode node, long min, long max)
{
    if (node == null) return true;  // Empty tree is valid

    // Node value must be strictly between min and max
    if (node.Val <= min || node.Val >= max)
        return false;

    // Left subtree: all values must be < current node
    // Right subtree: all values must be > current node
    return Validate(node.Left, min, node.Val)
        && Validate(node.Right, node.Val, max);
}
```

### Invert Binary Tree

```csharp
// Invert Binary Tree (Mirror)
// Problem: Swap left and right children for every node (create mirror image).
// Example: Tree:     4              4
//                   / \            / \
//                  2   7    →     7   2
//                 / \ / \        / \ / \
//                1  3 6  9      9  6 3  1
TreeNode InvertTree(TreeNode root)
{
    if (root == null) return null;  // Base case

    // Swap left and right children (tuple swap)
    (root.Left, root.Right) = (root.Right, root.Left);

    // Recursively invert subtrees
    InvertTree(root.Left);
    InvertTree(root.Right);

    return root;
}
```

### Lowest Common Ancestor

```csharp
// Lowest Common Ancestor in BST
// Problem: Find the lowest node that has both p and q as descendants.
// (A node can be a descendant of itself)
// Example: BST:      6
//                   / \
//                  2   8
//                 / \ / \
//                0  4 7  9
//         LCA(2, 8) → 6 (root is ancestor of both)
//         LCA(2, 4) → 2 (2 is ancestor of 4, and of itself)
// BST property lets us decide which subtree to search
TreeNode LowestCommonAncestorBST(TreeNode root, TreeNode p, TreeNode q)
{
    while (root != null)
    {
        if (p.Val < root.Val && q.Val < root.Val)
            root = root.Left;   // Both in left subtree
        else if (p.Val > root.Val && q.Val > root.Val)
            root = root.Right;  // Both in right subtree
        else
            return root;  // Split point: one left, one right (or found p or q)
    }
    return null;
}

// Lowest Common Ancestor in General Binary Tree (not BST)
// Can't use BST property, so search both subtrees
// Example: Tree:     3
//                   / \
//                  5   1
//                 / \ / \
//                6  2 0  8
//         LCA(5, 1) → 3
//         LCA(5, 4) → 5 (if 4 is descendant of 5)
TreeNode LowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q)
{
    // Base: reached null, or found p or q
    if (root == null || root == p || root == q)
        return root;

    // Search both subtrees
    var left = LowestCommonAncestor(root.Left, p, q);
    var right = LowestCommonAncestor(root.Right, p, q);

    // If both subtrees returned non-null, root is the LCA
    if (left != null && right != null)
        return root;

    // Otherwise, LCA is in whichever subtree returned non-null
    return left ?? right;
}
```

---

## Graph Basics

### Representations

```csharp
// Adjacency List (most common)
var graph = new Dictionary<int, List<int>>
{
    [0] = new List<int> { 1, 2 },
    [1] = new List<int> { 0, 3 },
    [2] = new List<int> { 0, 3 },
    [3] = new List<int> { 1, 2 }
};

// Adjacency Matrix
bool[,] matrix = new bool[4, 4];
matrix[0, 1] = true;
matrix[1, 0] = true;  // Undirected

// Edge List
var edges = new List<(int from, int to, int weight)>
{
    (0, 1, 5),
    (1, 2, 3),
    (0, 2, 10)
};
```

### When to Use Which

| Representation | Space | Edge Check | Iterate Neighbors |
|----------------|-------|------------|-------------------|
| Adjacency List | O(V + E) | O(degree) | O(degree) |
| Adjacency Matrix | O(V²) | O(1) | O(V) |
| Edge List | O(E) | O(E) | O(E) |

---

## Graph Traversals

### DFS (Depth-First Search)

Go as deep as possible, then backtrack.

```csharp
// DFS - Recursive
// Problem: Visit all reachable nodes from a starting node, going deep before wide.
// Example: Graph: 0 -- 1 -- 3
//                 |    |
//                 2 ---+
//         DFS from 0 might visit: 0, 1, 3, 2 (or 0, 2, 1, 3 depending on order)
void DFS(Dictionary<int, List<int>> graph, int node, HashSet<int> visited)
{
    if (visited.Contains(node)) return;  // Already visited - avoid cycles

    visited.Add(node);
    Console.WriteLine(node);  // Process node

    // Recursively visit all unvisited neighbors
    foreach (int neighbor in graph[node])
    {
        DFS(graph, neighbor, visited);
    }
}

// DFS - Iterative with Stack
// Same traversal, explicit stack instead of recursion call stack
void DFSIterative(Dictionary<int, List<int>> graph, int start)
{
    var visited = new HashSet<int>();
    var stack = new Stack<int>();
    stack.Push(start);

    while (stack.Count > 0)
    {
        int node = stack.Pop();

        if (visited.Contains(node)) continue;  // Skip if already visited
        visited.Add(node);

        Console.WriteLine(node);  // Process node

        // Push unvisited neighbors onto stack
        foreach (int neighbor in graph[node])
        {
            if (!visited.Contains(neighbor))
                stack.Push(neighbor);
        }
    }
}
```

**Use cases**: Path finding, cycle detection, topological sort, connected components

### BFS (Breadth-First Search)

Explore all neighbors before going deeper. **Shortest path in unweighted graphs.**

```csharp
// BFS - Basic Traversal
// Problem: Visit all reachable nodes level by level (closest nodes first).
// Key insight: BFS finds SHORTEST PATH in unweighted graphs!
// Example: Graph: 0 -- 1 -- 3
//                 |    |
//                 2 ---+
//         BFS from 0: 0, then [1,2], then [3] (by distance from 0)
void BFS(Dictionary<int, List<int>> graph, int start)
{
    var visited = new HashSet<int> { start };  // Mark start as visited immediately
    var queue = new Queue<int>();
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();
        Console.WriteLine(node);  // Process node

        foreach (int neighbor in graph[node])
        {
            if (!visited.Contains(neighbor))
            {
                visited.Add(neighbor);  // Mark visited BEFORE enqueueing
                queue.Enqueue(neighbor);
            }
        }
    }
}

// BFS with Distance Tracking
// Problem: Find shortest distance from start to all reachable nodes.
// Example: BFSDistance(graph, 0) → {0: 0, 1: 1, 2: 1, 3: 2}
Dictionary<int, int> BFSDistance(Dictionary<int, List<int>> graph, int start)
{
    var distance = new Dictionary<int, int> { [start] = 0 };
    var queue = new Queue<int>();
    queue.Enqueue(start);

    while (queue.Count > 0)
    {
        int node = queue.Dequeue();

        foreach (int neighbor in graph[node])
        {
            if (!distance.ContainsKey(neighbor))  // Not visited yet
            {
                distance[neighbor] = distance[node] + 1;  // One step further
                queue.Enqueue(neighbor);
            }
        }
    }

    return distance;
}
```

---

## Common Graph Problems

### Number of Islands (Grid DFS/BFS)

```csharp
// Number of Islands
// Problem: Given a 2D grid of '1's (land) and '0's (water), count the number of islands.
// An island is surrounded by water and formed by connecting adjacent lands horizontally
// or vertically (not diagonally).
// Example: grid = [["1","1","0","0","0"],
//                  ["1","1","0","0","0"],
//                  ["0","0","1","0","0"],
//                  ["0","0","0","1","1"]]
//          NumIslands → 3
int NumIslands(char[][] grid)
{
    if (grid.Length == 0) return 0;

    int count = 0;
    int rows = grid.Length;
    int cols = grid[0].Length;

    // Scan every cell
    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] == '1')  // Found unvisited land
            {
                count++;              // New island found
                DFSSink(grid, r, c);  // Sink entire island (mark as visited)
            }
        }
    }

    return count;
}

// Helper: DFS to mark all connected land cells as visited ('0')
void DFSSink(char[][] grid, int r, int c)
{
    // Boundary check and water check
    if (r < 0 || r >= grid.Length ||
        c < 0 || c >= grid[0].Length ||
        grid[r][c] != '1')
        return;

    grid[r][c] = '0';  // Mark visited (sink the land)

    // Explore all 4 directions (up, down, left, right)
    DFSSink(grid, r + 1, c);  // down
    DFSSink(grid, r - 1, c);  // up
    DFSSink(grid, r, c + 1);  // right
    DFSSink(grid, r, c - 1);  // left
}
```

### Detect Cycle in Directed Graph

```csharp
// Detect Cycle in Directed Graph
// Problem: Does the directed graph contain a cycle?
// Example: 0 → 1 → 2 → 0 (cycle: 0→1→2→0) → true
// Example: 0 → 1 → 2 (no cycle) → false
// Key insight: Track nodes in current DFS path (recursion stack).
// If we revisit a node that's in current path, we found a cycle.
bool HasCycle(Dictionary<int, List<int>> graph)
{
    var visited = new HashSet<int>();   // Globally visited nodes
    var inStack = new HashSet<int>();   // Nodes in current DFS path

    // Start DFS from each unvisited node (graph may be disconnected)
    foreach (int node in graph.Keys)
    {
        if (HasCycleDFS(graph, node, visited, inStack))
            return true;
    }

    return false;
}

bool HasCycleDFS(Dictionary<int, List<int>> graph, int node,
                 HashSet<int> visited, HashSet<int> inStack)
{
    if (inStack.Contains(node)) return true;   // Back edge = cycle!
    if (visited.Contains(node)) return false;  // Already fully explored

    visited.Add(node);
    inStack.Add(node);  // Add to current path

    if (graph.ContainsKey(node))
    {
        foreach (int neighbor in graph[node])
        {
            if (HasCycleDFS(graph, neighbor, visited, inStack))
                return true;
        }
    }

    inStack.Remove(node);  // Remove from current path (backtrack)
    return false;
}
```

### Clone Graph

```csharp
// Node class for graph problems
public class Node
{
    public int Val;
    public IList<Node> Neighbors;
}

// Clone Graph (Deep Copy)
// Problem: Create a deep copy of a connected undirected graph.
// Each node has a value and a list of neighbors.
// Example: Graph: 1 -- 2
//                 |    |
//                 4 -- 3
//         CloneGraph returns a NEW graph with same structure
// Key insight: Use a map from original node → cloned node to avoid duplicates
Node CloneGraph(Node node)
{
    if (node == null) return null;

    var clones = new Dictionary<Node, Node>();  // original → clone mapping
    return CloneDFS(node, clones);
}

Node CloneDFS(Node node, Dictionary<Node, Node> clones)
{
    // If already cloned, return the clone (handles cycles)
    if (clones.ContainsKey(node))
        return clones[node];

    // Create clone of current node
    var clone = new Node { Val = node.Val, Neighbors = new List<Node>() };
    clones[node] = clone;  // Map original to clone BEFORE recursing

    // Clone all neighbors recursively
    foreach (var neighbor in node.Neighbors)
    {
        clone.Neighbors.Add(CloneDFS(neighbor, clones));
    }

    return clone;
}
```

---

## DFS vs BFS

| Aspect | DFS | BFS |
|--------|-----|-----|
| Data Structure | Stack (or recursion) | Queue |
| Space | O(height) | O(width) |
| Shortest Path | No (unweighted) | Yes (unweighted) |
| Complete | Yes (finite graph) | Yes |
| Use Cases | Cycle detection, topological sort, path exists | Shortest path, level-order |

---

## Interview Tips

1. **Choose the right traversal**:
   > "For shortest path in an unweighted graph, I'll use BFS since it explores level by level."

2. **Always track visited**:
   > "I'll use a HashSet to track visited nodes and avoid infinite loops."

3. **Grid problems are graphs**:
   > "I can treat this 2D grid as a graph where each cell connects to its 4 neighbors."

4. **Recognize tree patterns**:
   > "Inorder traversal of a BST gives sorted order, which I can use to validate it."

5. **Space complexity**:
   > "DFS uses O(h) space where h is height, while BFS uses O(w) where w is the maximum width."

6. **Build the graph if needed**:
   ```csharp
   // From edge list to adjacency list
   var graph = new Dictionary<int, List<int>>();
   foreach (var (from, to) in edges)
   {
       if (!graph.ContainsKey(from))
           graph[from] = new List<int>();
       graph[from].Add(to);
   }
   ```
