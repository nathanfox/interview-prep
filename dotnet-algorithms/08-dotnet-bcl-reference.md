# .NET BCL Reference

Quick reference for .NET Base Class Library types you should know for interviews.

## Collections Overview

### System.Collections.Generic

| Type | Description | Key Operations |
|------|-------------|----------------|
| `List<T>` | Dynamic array | Add, Insert, Remove, IndexOf, Contains |
| `Dictionary<K,V>` | Hash table | Add, TryGetValue, ContainsKey, Remove |
| `HashSet<T>` | Unique values | Add, Contains, UnionWith, IntersectWith |
| `Queue<T>` | FIFO | Enqueue, Dequeue, Peek |
| `Stack<T>` | LIFO | Push, Pop, Peek |
| `LinkedList<T>` | Doubly-linked | AddFirst, AddLast, Remove |
| `SortedDictionary<K,V>` | Tree-based map | Same as Dictionary, sorted keys |
| `SortedSet<T>` | Tree-based set | Same as HashSet, sorted values |
| `SortedList<K,V>` | Array-based sorted | Index access, sorted keys |
| `PriorityQueue<E,P>` | Min-heap (.NET 6+) | Enqueue, Dequeue, Peek |

### System.Collections.Concurrent

| Type | Description | Use Case |
|------|-------------|----------|
| `ConcurrentDictionary<K,V>` | Thread-safe dictionary | Shared cache |
| `ConcurrentQueue<T>` | Thread-safe queue | Producer-consumer |
| `ConcurrentStack<T>` | Thread-safe stack | Concurrent LIFO |
| `ConcurrentBag<T>` | Unordered thread-safe | Same-thread add/take |
| `BlockingCollection<T>` | Bounded blocking | Producer-consumer with backpressure |

### System.Collections.Immutable

| Type | Description |
|------|-------------|
| `ImmutableList<T>` | Persistent list |
| `ImmutableDictionary<K,V>` | Persistent dictionary |
| `ImmutableHashSet<T>` | Persistent set |
| `ImmutableArray<T>` | Immutable array |

---

## LINQ Operators

### Filtering

```csharp
var filtered = items.Where(x => x.IsActive);
var distinct = items.Distinct();
var ofType = objects.OfType<string>();  // Filter by type
```

### Projection

```csharp
var projected = items.Select(x => x.Name);
var flattened = lists.SelectMany(list => list);  // Flatten nested
```

### Ordering

```csharp
var ordered = items.OrderBy(x => x.Name);
var descending = items.OrderByDescending(x => x.Date);
var multiKey = items.OrderBy(x => x.Last).ThenBy(x => x.First);
var reversed = items.Reverse();
```

### Grouping

```csharp
var groups = items.GroupBy(x => x.Category);
var lookup = items.ToLookup(x => x.Category);  // Like GroupBy but materialized
```

### Aggregation

```csharp
int count = items.Count();
int sum = items.Sum(x => x.Value);
double avg = items.Average(x => x.Value);
int max = items.Max(x => x.Value);
int min = items.Min(x => x.Value);

// Custom aggregation
int product = items.Aggregate(1, (acc, x) => acc * x.Value);
```

### Element Access

```csharp
var first = items.First();                    // Throws if empty
var firstOrNull = items.FirstOrDefault();     // Default if empty
var single = items.Single();                  // Throws if not exactly one
var singleOrNull = items.SingleOrDefault();
var last = items.Last();
var elementAt = items.ElementAt(5);
```

### Quantifiers

```csharp
bool any = items.Any();                       // Has elements?
bool anyMatch = items.Any(x => x.IsValid);    // Any match condition?
bool all = items.All(x => x.IsValid);         // All match?
bool contains = items.Contains(item);
```

### Set Operations

```csharp
var union = set1.Union(set2);
var intersect = set1.Intersect(set2);
var except = set1.Except(set2);               // In set1 but not set2
var concat = list1.Concat(list2);             // Append
var zip = list1.Zip(list2, (a, b) => a + b);  // Pair elements
```

### Partitioning

```csharp
var taken = items.Take(5);
var skipped = items.Skip(5);
var takeWhile = items.TakeWhile(x => x.IsValid);
var skipWhile = items.SkipWhile(x => x.IsValid);
var chunk = items.Chunk(10);  // .NET 6+
```

### Conversion

```csharp
var array = items.ToArray();
var list = items.ToList();
var dict = items.ToDictionary(x => x.Id);
var dict2 = items.ToDictionary(x => x.Id, x => x.Name);
var set = items.ToHashSet();
var lookup = items.ToLookup(x => x.Category);
```

---

## Searching & Sorting APIs

### Array Methods

```csharp
int[] arr = { 5, 2, 8, 1, 9 };

// Sorting (in-place, uses introsort)
Array.Sort(arr);
Array.Sort(arr, (a, b) => b.CompareTo(a));  // Descending

// Binary search (requires sorted array)
int index = Array.BinarySearch(arr, 5);
// Returns negative if not found: ~index = insertion point

// Other useful methods
Array.Reverse(arr);
Array.Fill(arr, 0);
Array.Copy(source, dest, length);
int idx = Array.IndexOf(arr, 5);
bool exists = Array.Exists(arr, x => x > 5);
int found = Array.Find(arr, x => x > 5);
int[] all = Array.FindAll(arr, x => x > 5);
```

### List<T> Methods

```csharp
var list = new List<int> { 5, 2, 8, 1, 9 };

// Sorting
list.Sort();
list.Sort((a, b) => b.CompareTo(a));

// Binary search
int index = list.BinarySearch(5);

// Finding
int idx = list.IndexOf(5);
int lastIdx = list.LastIndexOf(5);
int found = list.Find(x => x > 5);
List<int> all = list.FindAll(x => x > 5);
bool exists = list.Exists(x => x > 5);
bool any = list.TrueForAll(x => x > 0);

// Manipulation
list.Reverse();
list.RemoveAll(x => x < 5);
list.ForEach(x => Console.WriteLine(x));
```

---

## String APIs

### String Methods

```csharp
string s = "Hello, World!";

// Searching
int idx = s.IndexOf("World");           // 7
int lastIdx = s.LastIndexOf('o');       // 8
bool contains = s.Contains("World");    // true
bool starts = s.StartsWith("Hello");    // true
bool ends = s.EndsWith("!");            // true

// Extraction
string sub = s.Substring(0, 5);         // "Hello"
string sub2 = s[0..5];                  // "Hello" (range)
char c = s[0];                          // 'H'

// Manipulation
string upper = s.ToUpper();
string lower = s.ToLower();
string trimmed = "  text  ".Trim();
string replaced = s.Replace("World", "C#");
string[] parts = s.Split(',');
string[] words = s.Split(' ', StringSplitOptions.RemoveEmptyEntries);

// Static methods
string joined = string.Join(", ", array);
bool isEmpty = string.IsNullOrEmpty(s);
bool isBlank = string.IsNullOrWhiteSpace(s);
int cmp = string.Compare(a, b, StringComparison.OrdinalIgnoreCase);
```

### StringBuilder

```csharp
var sb = new StringBuilder();

sb.Append("Hello");
sb.AppendLine(" World");
sb.AppendFormat("Value: {0}", 42);
sb.Insert(0, "Start: ");
sb.Replace("World", "C#");
sb.Remove(0, 7);
sb.Clear();

string result = sb.ToString();
```

### Span<char> for Performance

```csharp
ReadOnlySpan<char> span = "Hello World".AsSpan();
ReadOnlySpan<char> hello = span.Slice(0, 5);  // No allocation
bool eq = span.StartsWith("Hello".AsSpan());

// Parsing without allocations
ReadOnlySpan<char> number = "12345".AsSpan();
int parsed = int.Parse(number);
```

---

## Math & Numeric

```csharp
// Math class
int abs = Math.Abs(-5);
double pow = Math.Pow(2, 10);       // 1024
double sqrt = Math.Sqrt(16);        // 4
int max = Math.Max(a, b);
int min = Math.Min(a, b);
double floor = Math.Floor(3.7);     // 3
double ceil = Math.Ceiling(3.2);    // 4
double round = Math.Round(3.5);     // 4 (banker's rounding)
int sign = Math.Sign(-5);           // -1

// Clamping (.NET Core 2.0+)
int clamped = Math.Clamp(value, min, max);

// Random
var rand = new Random();
int r = rand.Next(1, 100);          // [1, 100)
double d = rand.NextDouble();       // [0.0, 1.0)

// Bit operations
int setBits = BitOperations.PopCount((uint)n);  // Count 1s
int leadingZeros = BitOperations.LeadingZeroCount((uint)n);
bool isPowerOf2 = BitOperations.IsPow2(n);
```

---

## Date & Time

```csharp
// DateTime
DateTime now = DateTime.Now;
DateTime utc = DateTime.UtcNow;
DateTime date = new DateTime(2024, 1, 15);
DateTime parsed = DateTime.Parse("2024-01-15");

// Manipulation
DateTime tomorrow = now.AddDays(1);
DateTime nextMonth = now.AddMonths(1);
TimeSpan diff = date2 - date1;

// Formatting
string iso = now.ToString("o");                // ISO 8601
string custom = now.ToString("yyyy-MM-dd");

// DateTimeOffset (preferred for time zones)
DateTimeOffset dto = DateTimeOffset.UtcNow;

// TimeSpan
TimeSpan span = TimeSpan.FromHours(2);
TimeSpan duration = new TimeSpan(1, 30, 0);    // 1h 30m

// DateOnly / TimeOnly (.NET 6+)
DateOnly dateOnly = DateOnly.FromDateTime(DateTime.Now);
TimeOnly timeOnly = TimeOnly.FromDateTime(DateTime.Now);
```

---

## Async & Parallel APIs

### Task APIs

```csharp
// Creating tasks
Task task = Task.Run(() => DoWork());
Task<int> taskWithResult = Task.Run(() => Compute());

// Waiting
await task;
int result = await taskWithResult;
await Task.WhenAll(task1, task2);
Task first = await Task.WhenAny(task1, task2);

// Delays
await Task.Delay(1000);
await Task.Delay(TimeSpan.FromSeconds(1));

// Completed tasks
Task done = Task.CompletedTask;
Task<int> fromResult = Task.FromResult(42);
```

### Parallel APIs

```csharp
// Parallel loops
Parallel.For(0, 100, i => Process(i));
Parallel.ForEach(items, item => Process(item));

// With options
var opts = new ParallelOptions { MaxDegreeOfParallelism = 4 };
Parallel.ForEach(items, opts, item => Process(item));

// PLINQ
var results = data.AsParallel()
    .Where(x => x.IsValid)
    .Select(x => Transform(x))
    .ToList();
```

---

## Memory & Span

```csharp
// Span<T> - stack-only view into contiguous memory
Span<int> span = stackalloc int[100];
Span<int> arraySpan = array.AsSpan();
Span<int> slice = arraySpan.Slice(10, 20);

// Memory<T> - heap-safe version of Span
Memory<int> memory = array.AsMemory();
Memory<int> slice = memory.Slice(10, 20);

// ArrayPool for reducing allocations
var pool = ArrayPool<byte>.Shared;
byte[] buffer = pool.Rent(1024);
try
{
    // Use buffer
}
finally
{
    pool.Return(buffer);
}
```

---

## Quick Decision Guide

| Need | Use |
|------|-----|
| Dynamic array | `List<T>` |
| Key-value lookup | `Dictionary<K,V>` |
| Unique values | `HashSet<T>` |
| Sorted keys | `SortedDictionary<K,V>` |
| FIFO queue | `Queue<T>` |
| LIFO stack | `Stack<T>` |
| Priority queue | `PriorityQueue<E,P>` |
| Thread-safe dictionary | `ConcurrentDictionary<K,V>` |
| Producer-consumer | `BlockingCollection<T>` or `Channel<T>` |
| Build string efficiently | `StringBuilder` |
| Parse without allocation | `Span<char>` |
| Query collections | LINQ |
| CPU-bound parallelism | `Parallel.For` / PLINQ |
| I/O-bound async | `async/await` |
