# Collections & Complexity

Understanding the fundamental data structures and their time/space complexity is essential for technical interviews.

## Arrays vs Lists vs LinkedLists

### Arrays (`T[]`)

Fixed-size, contiguous memory allocation.

| Operation | Time Complexity |
|-----------|-----------------|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Search (sorted) | O(log n) with binary search |
| Insert/Delete | O(n) - requires shifting elements |

```csharp
int[] numbers = new int[5];
int[] initialized = { 1, 2, 3, 4, 5 };

// Access
int value = initialized[2]; // O(1)

// Resize requires creating new array
int[] larger = new int[10];
Array.Copy(initialized, larger, initialized.Length);
```

### List<T>

Dynamic array that resizes automatically. Internally uses an array that doubles when capacity is exceeded.

| Operation | Time Complexity |
|-----------|-----------------|
| Access by index | O(1) |
| Add (end) | O(1) amortized |
| Insert (middle) | O(n) |
| Remove (middle) | O(n) |
| Contains/IndexOf | O(n) |

```csharp
var list = new List<int> { 1, 2, 3 };

list.Add(4);           // O(1) amortized
list.Insert(0, 0);     // O(n) - shifts elements
list.RemoveAt(2);      // O(n) - shifts elements
bool found = list.Contains(3); // O(n)
```

**When to use:**
- Need dynamic sizing
- Frequent access by index
- Mostly adding to the end

### LinkedList<T>

Doubly-linked list with nodes containing references to previous and next.

| Operation | Time Complexity |
|-----------|-----------------|
| Access by index | O(n) |
| Add (beginning/end) | O(1) |
| Insert (at node) | O(1) |
| Remove (at node) | O(1) |
| Find node | O(n) |

```csharp
var linked = new LinkedList<int>();

linked.AddFirst(1);    // O(1)
linked.AddLast(3);     // O(1)

var node = linked.Find(1);  // O(n)
linked.AddAfter(node, 2);   // O(1)
```

**When to use:**
- Frequent insertions/deletions in the middle (when you have the node reference)
- No need for random access
- Implementing queues/deques

---

## Hash-Based Collections

### Dictionary<TKey, TValue>

Hash table implementation for key-value pairs.

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Add | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Lookup | O(1) | O(n) |
| ContainsKey | O(1) | O(n) |

```csharp
var dict = new Dictionary<string, int>
{
    ["apple"] = 1,
    ["banana"] = 2
};

dict["cherry"] = 3;              // Add: O(1)
int value = dict["apple"];       // Lookup: O(1)
bool exists = dict.ContainsKey("banana"); // O(1)
dict.Remove("apple");            // O(1)

// Safe lookup
if (dict.TryGetValue("cherry", out int count))
{
    Console.WriteLine(count);
}
```

### HashSet<T>

Hash table for unique values only.

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Add | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Contains | O(1) | O(n) |

```csharp
var set = new HashSet<int> { 1, 2, 3 };

set.Add(4);           // O(1)
set.Add(1);           // O(1) - no duplicate added
bool has = set.Contains(2); // O(1)

// Set operations
var other = new HashSet<int> { 3, 4, 5 };
set.UnionWith(other);        // { 1, 2, 3, 4, 5 }
set.IntersectWith(other);    // { 3, 4 }
set.ExceptWith(other);       // { 1, 2 }
```

### How Hashing Works

1. **`GetHashCode()`** is called on the key to produce an integer hash code
2. **Bucket index** is computed: `hashCode % bucketCount`
3. **Key-value pair** is stored in that bucket
4. **Collision handling**: .NET uses chaining (linked lists in buckets)

**Why prime bucket counts matter:**
Using a prime number for bucket count helps distribute keys more evenly. When bucket count shares factors with hash codes (e.g., both even), keys cluster into fewer buckets. Prime numbers have no common factors, so `hashCode % prime` spreads values better. .NET's `Dictionary` uses prime bucket sizes internally (3, 7, 11, 17, 23...).

**Built-in type hash codes:**
- `string`: Hash based on character contents
- `int`: The value itself is the hash code
- `object`: Default is based on reference (memory address)

```csharp
// Custom type as dictionary key - must override GetHashCode and Equals
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public override int GetHashCode()
    {
        return HashCode.Combine(Name, Age);
    }

    public override bool Equals(object obj)
    {
        return obj is Person other
            && Name == other.Name
            && Age == other.Age;
    }
}
```

### Why Worst Case is O(n)

**Hash collisions** occur when different keys produce the same bucket index. When this happens, multiple items are stored in the same bucket as a chain.

Worst case O(n) happens when:
- **All keys hash to the same bucket** - every lookup must scan all n items
- **Pathological hash function** - e.g., `GetHashCode() => 42;`
- **Resize triggered** - adding an item that causes rehashing of all entries

```csharp
// Terrible hash function - forces O(n) lookups
public override int GetHashCode() => 42; // Everything collides!
```

**In practice**, with a good hash function and .NET's automatic resizing (load factor ~0.72), collisions are rare and operations remain O(1) amortized.

---

## Trees

### Binary Search Tree (BST) Concepts

A tree where each node has at most two children, with left < parent < right.

| Operation | Average | Worst (unbalanced) |
|-----------|---------|-------------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

### Sorted Collections in .NET

#### SortedDictionary<TKey, TValue>

Red-black tree implementation (self-balancing BST).

| Operation | Time Complexity |
|-----------|-----------------|
| Add | O(log n) |
| Remove | O(log n) |
| Lookup | O(log n) |
| Enumerate | O(n) in sorted order |

```csharp
var sorted = new SortedDictionary<string, int>
{
    ["banana"] = 2,
    ["apple"] = 1,
    ["cherry"] = 3
};

// Iteration is in key order: apple, banana, cherry
foreach (var kvp in sorted)
{
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
}
```

#### SortedSet<T>

Red-black tree for unique sorted values.

```csharp
var sortedSet = new SortedSet<int> { 5, 1, 3, 2, 4 };

// Always enumerated in order: 1, 2, 3, 4, 5
var min = sortedSet.Min;  // 1
var max = sortedSet.Max;  // 5

// Range operations
var range = sortedSet.GetViewBetween(2, 4); // { 2, 3, 4 }
```

**When to use sorted vs hash:**
- **Hash** (`Dictionary`, `HashSet`): O(1) operations, no ordering needed
- **Sorted** (`SortedDictionary`, `SortedSet`): Need ordered enumeration or range queries

---

## Graphs

### Adjacency List

Most common representation. Each vertex stores a list of its neighbors.

```csharp
// Using Dictionary
var graph = new Dictionary<int, List<int>>
{
    [0] = new List<int> { 1, 2 },
    [1] = new List<int> { 0, 3 },
    [2] = new List<int> { 0, 3 },
    [3] = new List<int> { 1, 2 }
};

// Check if edge exists between two vertices - O(degree)
bool AreAdjacent(int u, int v) =>
    graph.TryGetValue(u, out var neighbors) && neighbors.Contains(v);

// Get all neighbors of a vertex - O(1) to retrieve, O(degree) to iterate
IEnumerable<int> GetNeighbors(int v) =>
    graph.TryGetValue(v, out var neighbors) ? neighbors : Enumerable.Empty<int>();

// Add edge (undirected graph) - O(1)
void AddEdge(int u, int v)
{
    if (!graph.ContainsKey(u)) graph[u] = new List<int>();
    if (!graph.ContainsKey(v)) graph[v] = new List<int>();
    graph[u].Add(v);
    graph[v].Add(u);
}
```

**Complexity breakdown:**

| Operation | Complexity | Explanation |
|-----------|------------|-------------|
| Space | O(V + E) | V entries in dictionary + total of E neighbors across all lists |
| Check edge exists | O(degree) | Must scan neighbor list: `graph[u].Contains(v)` |
| Iterate neighbors | O(degree) | Just traverse the list for that vertex |
| Add edge | O(1) | Append to neighbor list |
| Remove edge | O(degree) | Find and remove from neighbor list |
| Add vertex | O(1) | Add new key to dictionary |

**Degree** = number of edges connected to a vertex. In sparse graphs, degree << V, making adjacency lists very efficient.

**Sparse vs Dense graphs:**
- **Sparse**: E ≈ O(V) — most vertices connect to few others (e.g., social networks, road maps, web links)
- **Dense**: E ≈ O(V²) — most vertices connect to most others (e.g., complete graphs, distance matrices)

Most real-world graphs are sparse. A social network with 1 million users doesn't have 1 trillion friendships—each user has maybe hundreds of connections.

### Adjacency Matrix

2D array where `matrix[i][j]` indicates edge between i and j.

```csharp
// For 4 vertices
int V = 4;
bool[,] matrix = new bool[V, V];

// Add edge (undirected) - O(1)
void AddEdge(int u, int v)
{
    matrix[u, v] = true;
    matrix[v, u] = true;
}

// Check if edge exists - O(1)
bool AreAdjacent(int u, int v) => matrix[u, v];

// Get all neighbors - O(V)
IEnumerable<int> GetNeighbors(int v)
{
    for (int i = 0; i < V; i++)
        if (matrix[v, i]) yield return i;
}

// Example usage
AddEdge(0, 1);
AddEdge(0, 2);
bool connected = AreAdjacent(0, 1);  // true - O(1)
var neighbors = GetNeighbors(0);      // [1, 2] - O(V)
```

**Complexity breakdown:**

| Operation | Complexity | Explanation |
|-----------|------------|-------------|
| Space | O(V²) | Always allocates V×V cells regardless of edges |
| Check edge exists | O(1) | Direct array access: `matrix[u, v]` |
| Iterate neighbors | O(V) | Must check every possible vertex |
| Add edge | O(1) | Direct array assignment |
| Remove edge | O(1) | Direct array assignment |

**When to use which:**
- **Adjacency List**: Sparse graphs, most real-world graphs
- **Adjacency Matrix**: Dense graphs, need O(1) edge lookup

**Note on matrix types:** The BCL doesn't have a general-purpose matrix type. For graphs, use `bool[,]` or `int[,]` arrays. `System.Numerics` has `Matrix3x2` and `Matrix4x4` but these are fixed-size for graphics transforms. For linear algebra (inversion, determinants, etc.), use NuGet packages like **MathNet.Numerics**.

---

## Big-O Quick Reference

| Structure | Access | Search | Insert | Delete |
|-----------|--------|--------|--------|--------|
| Array | O(1) | O(n) | O(n) | O(n) |
| List<T> | O(1) | O(n) | O(n)* | O(n) |
| LinkedList<T> | O(n) | O(n) | O(1)** | O(1)** |
| Dictionary<K,V> | - | O(1) | O(1) | O(1) |
| HashSet<T> | - | O(1) | O(1) | O(1) |
| SortedDictionary<K,V> | - | O(log n) | O(log n) | O(log n) |
| SortedSet<T> | - | O(log n) | O(log n) | O(log n) |
| Stack<T> | O(1) top | O(n) | O(1) | O(1) |
| Queue<T> | O(1) front | O(n) | O(1) | O(1) |

\* O(1) amortized at end
\** When you have the node reference

---

## Space Complexity

**Space complexity** = extra memory needed beyond the input.

| Term | Meaning |
|------|---------|
| O(1) space | Only a few variables, regardless of input size ("in-place") |
| O(n) space | Need storage proportional to input size |

```csharp
// O(1) space - just a few variables
int sum = 0;
for (int i = 0; i < nums.Length; i++)
    sum += nums[i];

// O(n) space - creating a new collection
var set = new HashSet<int>(nums);

// O(1) space but modifies input
Array.Sort(nums);  // In-place
```

### Time-Space Trade-offs

Often you can trade space for time:

| Problem | Time-Optimized | Space-Optimized |
|---------|----------------|-----------------|
| Find duplicates | O(n) time, O(n) space (HashSet) | O(n log n) time, O(1) space (sort first) |
| Two Sum | O(n) time, O(n) space (Dictionary) | O(n²) time, O(1) space (nested loops) |
| Longest Consecutive | O(n) time, O(n) space (HashSet) | O(n log n) time, O(1) space (sort first) |

**Interview tip:** When presenting a solution, mention the trade-off:
> "This HashSet approach is O(n) time but uses O(n) extra space. If space is constrained, I could sort in-place for O(n log n) time with O(1) space."

---

## Interview Tips

1. **Know trade-offs**: "I'd use `Dictionary` for O(1) lookups, but if I need sorted keys, I'd switch to `SortedDictionary` and accept O(log n)."

2. **Mention BCL**: "In production, I'd use `HashSet<T>` rather than implementing my own hash table."

3. **Discuss space**: "The hash-based approach uses O(n) extra space for the set."

4. **Consider edge cases**: Empty collections, single elements, duplicates.
