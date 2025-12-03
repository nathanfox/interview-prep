# .NET Algorithm & Data Structures Interview Prep

A study guide for preparing for technical interviews focused on C#/.NET, covering core data structures, algorithms, and their BCL equivalents.

## Purpose

This guide serves as a structured study resource for software engineers preparing for technical interviews. The focus is on understanding classic data structures and algorithms while knowing when **.NET already has them built-in** so you don't reinvent the wheel.

> The central aim of a DS&A interview is to demonstrate your ability to be a great engineering teammate by highlighting your strong problem-solving, coding, and communication skills.

## Interview Strategy

Before diving into the technical content, understand **how** to approach the interview itself.

### Core Principles

- **Think out loud** - Showcase your communication skills by discussing your approach and walking through your implementation as you code
- **Ask questions** - Clarify assumptions and ambiguities before solving; ensure you're solving the correct problem
- **Start simple, then optimize** - Begin with a brute-force solution, then improve it
- **Use hints** - If the interviewer offers guidance, incorporate it into your approach

### Interview Structure

#### 1. Understand the Problem
- Don't start coding immediately - spend time reading and rereading the question
- Repeat the problem back in your own words
- Ask clarifying questions:
  - How large is the range of values? What kind of values exist?
  - How large is the size of the input? Are there duplicates?
  - What are extreme/edge cases?
  - Should I optimize for time, space, or both?

#### 2. Talk Through the Brute-Force Solution
- Always give a solution, even if it's O(n²) or worse
- Explain the time and space complexity of your naive approach
- Let the interviewer know what concessions you're making
- **A working brute-force solution is always better than a half-baked optimal one**

#### 3. Optimize Your Solution
If asked to improve, consider:
- Re-examine constraints and assumptions
- Think of similar problems you've solved
- Solve an example by hand - what patterns emerge?
- Identify inefficiencies that a better data structure could solve

#### 4. Code Your Solution
- **Don't code in silence** - explain what you're doing and why
- Use good style, meaningful names, and demonstrate modularity
- Avoid single-letter variables (except loop counters)
- Leave time to check for bugs and edge cases

#### 5. Test Your Solution
- Demonstrate that you care about correctness
- Test with: large/small valid inputs, invalid inputs, edge cases
- Walk through code manually, tracking variable values
- Discuss automated testing approaches if time permits

## Study Areas

### 1. [Collections & Complexity](01-collections-and-complexity.md)
- Arrays vs Lists vs LinkedLists
- Hash-based collections (`Dictionary<TKey, TValue>`, `HashSet<T>`)
- Trees and sorted structures
- Graphs (adjacency list vs matrix)
- Big-O analysis

### 2. [Searching & Sorting](02-searching-and-sorting.md)
- Linear and binary search
- Sorting algorithms (quicksort, mergesort, heapsort, insertion sort)
- BCL methods: `Array.Sort()`, `List<T>.Sort()`, `BinarySearch()`
- LINQ ordering operators

### 3. [Strings & Text Problems](03-strings-and-text.md)
- Anagrams and permutations
- Frequency counting
- Substring search concepts
- `string`, `StringBuilder`, `Span<char>`

### 4. [Hashing, Sets & Maps](04-hashing-sets-maps.md)
- `Dictionary<TKey, TValue>` and `HashSet<T>`
- Collision handling
- Hash-based vs tree-based vs list-based collections
- Common patterns: duplicates, two-sum, unique characters

### 5. [Classic Coding Patterns](05-classic-coding-patterns.md)
- Two pointers / sliding window
- Prefix sums
- Sorting + sweep (intervals)
- Greedy algorithms
- Dynamic programming basics

### 6. [Trees & Graphs](06-trees-and-graphs.md)
- Tree traversals (DFS: preorder, inorder, postorder; BFS)
- Graph traversals (BFS, DFS)
- Cycle detection
- Shortest path in unweighted graphs

### 7. [Concurrency & Async](07-concurrency-and-async.md)
- `async`/`await` semantics
- Task vs Thread
- Synchronization primitives (`lock`, `SemaphoreSlim`)
- Concurrent collections

### 8. [.NET BCL Reference](08-dotnet-bcl-reference.md)
- Collections overview
- LINQ operators
- Searching and sorting APIs
- Parallelism and async utilities

### 9. [Debugging & Output Helpers](09-debugging-and-output.md)
- Dumpify for LINQPad-style `.Dump()`
- Quick output helpers
- .NET CLI commands

## Study Approach

### Step 1: Refresh Core DS/Algos
For each structure, be able to answer:
- What's the typical Big-O for insert, lookup, delete?
- When would I choose this vs an alternative?

### Step 2: Map Concepts to .NET Types
| Concept | .NET Type |
|---------|-----------|
| Dynamic array | `List<T>` |
| Hash map | `Dictionary<TKey, TValue>` |
| Hash set | `HashSet<T>` |
| Ordered map | `SortedDictionary<TKey, TValue>` |
| Ordered set | `SortedSet<T>` |
| Queue | `Queue<T>` |
| Stack | `Stack<T>` |
| Priority queue | `PriorityQueue<TElement, TPriority>` |

### Step 3: Practice in Idiomatic C#
- Use `List<T>`, `Dictionary`, `HashSet`, LINQ
- Demonstrate knowledge of `var`, expression-bodied members, records, pattern matching
- Try problems with both loops and LINQ-heavy approaches

### Step 4: Know When to Use the BCL
> "In production, I would use `Dictionary<TKey, TValue>` here instead of implementing a hash table from scratch, because it's heavily optimized and well-tested. The important part is picking the right structure and understanding its complexity."

## Resources

- [How to Succeed in Data Structures and Algorithms Interview](https://blog.pramp.com/how-to-succeed-in-data-structures-and-algorithms-interview-2ad1a28041b6) - Pramp
- [Microsoft .NET Documentation](https://docs.microsoft.com/en-us/dotnet/)
- [Big O Cheat Sheet](https://www.bigocheatsheet.com/)
- [Pramp](https://www.pramp.com/) - Free peer-to-peer mock interviews
