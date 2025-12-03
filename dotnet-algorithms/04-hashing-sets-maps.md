# Hashing, Sets & Maps

Hash-based data structures are fundamental to solving many interview problems efficiently.

## How Hashing Works

### The Basics

1. **Hash function**: Converts a key to an integer (hash code)
2. **Bucket index**: `hashCode % bucketCount` determines storage location
3. **Collision handling**: Multiple keys may hash to the same bucket

```
Key "apple" → GetHashCode() → 12345 → 12345 % 10 → Bucket 5
Key "banana" → GetHashCode() → 67895 → 67895 % 10 → Bucket 5 (collision!)
```

### Collision Resolution

**.NET uses chaining**: Each bucket contains a linked list of entries.

```
Bucket 0: []
Bucket 1: [("cat", value1)]
Bucket 2: []
Bucket 3: [("dog", value2) -> ("elk", value3)]  // Chain of 2
Bucket 4: []
...
```

**Impact on performance:**
- Few collisions: O(1) average
- Many collisions: Degrades toward O(n)
- Load factor (~0.72) triggers resize/rehash — O(n) to rehash all items

**Pre-size to avoid resize overhead:**
```csharp
// If you know the size upfront, specify capacity
var dict = new Dictionary<string, int>(capacity: 1000);
var set = new HashSet<int>(capacity: 500);
```

### Good Hash Functions

A good hash function:
- Distributes keys uniformly across buckets
- Minimizes collisions
- Is fast to compute

```csharp
// For custom types, override GetHashCode and Equals
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }

    public override int GetHashCode()
    {
        // Use HashCode.Combine for multiple fields
        return HashCode.Combine(FirstName, LastName, BirthDate);
    }

    public override bool Equals(object obj)
    {
        return obj is Person other
            && FirstName == other.FirstName
            && LastName == other.LastName
            && BirthDate == other.BirthDate;
    }
}
```

---

## Dictionary<TKey, TValue>

The workhorse of C# - hash table mapping keys to values.

### Complexity

| Operation | Average | Worst |
|-----------|---------|-------|
| Add | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Lookup | O(1) | O(n) |
| ContainsKey | O(1) | O(n) |
| ContainsValue | O(n) | O(n) |

### Common Operations

```csharp
var dict = new Dictionary<string, int>();

// Adding
dict["apple"] = 1;
dict.Add("banana", 2);  // Throws if key exists
dict.TryAdd("cherry", 3);  // Returns false if key exists

// Lookup
int value = dict["apple"];  // Throws if key doesn't exist
if (dict.TryGetValue("apple", out int val))
{
    // Safe lookup
}

// Check existence
bool hasKey = dict.ContainsKey("apple");  // O(1)
bool hasValue = dict.ContainsValue(1);    // O(n) - avoid!

// Remove
dict.Remove("apple");

// Iteration
foreach (var kvp in dict)
{
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
}

// Get keys or values
var keys = dict.Keys;    // ICollection<TKey>
var values = dict.Values; // ICollection<TValue>
```

### Common Patterns

```csharp
// Counting frequency
var freq = new Dictionary<char, int>();
foreach (char c in text)
{
    freq[c] = freq.GetValueOrDefault(c) + 1;
}

// Grouping items
var groups = new Dictionary<string, List<int>>();
foreach (var item in items)
{
    if (!groups.ContainsKey(item.Category))
        groups[item.Category] = new List<int>();
    groups[item.Category].Add(item.Value);
}

// Two-sum pattern: find two numbers that sum to target
int[] TwoSum(int[] nums, int target)
{
    // Map each value to its index for O(1) lookup
    var seen = new Dictionary<int, int>();  // value -> index

    for (int i = 0; i < nums.Length; i++)
    {
        // For current number, what value would we need to hit target?
        int complement = target - nums[i];

        // Have we seen that value before?
        if (seen.TryGetValue(complement, out int j))
            return new[] { j, i };  // Found it! Return both indices

        // Remember this value and its index for future iterations
        seen[nums[i]] = i;
    }

    return Array.Empty<int>();  // No solution found
}
```

---

## HashSet<T>

Unordered collection of unique elements.

### Complexity

| Operation | Average | Worst |
|-----------|---------|-------|
| Add | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Contains | O(1) | O(n) |

### Common Operations

```csharp
var set = new HashSet<int> { 1, 2, 3 };

// Add (returns false if already exists)
bool added = set.Add(4);  // true
bool duplicate = set.Add(1);  // false

// Remove
set.Remove(2);

// Check existence
bool contains = set.Contains(3);  // O(1)

// Set operations
var other = new HashSet<int> { 3, 4, 5 };

set.UnionWith(other);      // set = { 1, 2, 3, 4, 5 }
set.IntersectWith(other);  // set = { 3, 4 }
set.ExceptWith(other);     // set = { 1, 2 }
set.SymmetricExceptWith(other);  // XOR: elements in one but not both

// Non-mutating checks
bool isSubset = set.IsSubsetOf(other);
bool isSuperset = set.IsSupersetOf(other);
bool overlaps = set.Overlaps(other);
bool setsEqual = set.SetEquals(other);
```

### Common Patterns

```csharp
// Find duplicates
bool HasDuplicates(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int num in nums)
    {
        if (!seen.Add(num))
            return true;
    }
    return false;
}

// Remove duplicates (preserving order)
List<int> RemoveDuplicates(int[] nums)
{
    var seen = new HashSet<int>();
    var result = new List<int>();

    foreach (int num in nums)
    {
        if (seen.Add(num))
            result.Add(num);
    }
    return result;
}

// Find intersection of two arrays
int[] Intersection(int[] nums1, int[] nums2)
{
    var set1 = new HashSet<int>(nums1);
    var set2 = new HashSet<int>(nums2);
    set1.IntersectWith(set2);
    return set1.ToArray();
}

// Check if string has all unique characters
bool AllUnique(string s)
{
    var seen = new HashSet<char>();
    foreach (char c in s)
    {
        if (!seen.Add(c))
            return false;
    }
    return true;
}
```

---

## Hash vs Tree vs List

### When to Use What

| Need | Best Choice | Why |
|------|-------------|-----|
| Fast lookup by key | `Dictionary<K,V>` | O(1) average |
| Fast contains check | `HashSet<T>` | O(1) average |
| Ordered keys | `SortedDictionary<K,V>` | O(log n), sorted iteration |
| Ordered unique values | `SortedSet<T>` | O(log n), sorted iteration |
| Frequent iteration, rare lookup | `List<T>` | Better cache locality |
| Range queries | `SortedSet<T>` | `GetViewBetween()` |

### Comparison Table

| Collection | Add | Remove | Contains | Ordered |
|------------|-----|--------|----------|---------|
| `List<T>` | O(1)* | O(n) | O(n) | By insertion |
| `HashSet<T>` | O(1) | O(1) | O(1) | No |
| `SortedSet<T>` | O(log n) | O(log n) | O(log n) | Yes |
| `Dictionary<K,V>` | O(1) | O(1) | O(1) | No |
| `SortedDictionary<K,V>` | O(log n) | O(log n) | O(log n) | Yes |

\* Amortized

---

## Common Interview Problems

### Two Sum

```csharp
// O(n) time, O(n) space
int[] TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>();

    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (map.TryGetValue(complement, out int j))
            return new[] { j, i };
        map[nums[i]] = i;
    }

    return Array.Empty<int>();
}
```

### Contains Duplicate

```csharp
// O(n) time, O(n) space
bool ContainsDuplicate(int[] nums)
{
    return nums.Length != new HashSet<int>(nums).Count;
}

// Or with early exit
bool ContainsDuplicateEarly(int[] nums)
{
    var seen = new HashSet<int>();
    foreach (int num in nums)
    {
        if (!seen.Add(num))
            return true;
    }
    return false;
}
```

### Group Anagrams

```csharp
IList<IList<string>> GroupAnagrams(string[] strs)
{
    // Key insight: anagrams have the same letters, so when sorted they're identical
    // "eat" -> "aet", "tea" -> "aet", "ate" -> "aet" (all map to same key)
    var groups = new Dictionary<string, List<string>>();

    foreach (string s in strs)
    {
        // Create canonical key by sorting characters
        var chars = s.ToCharArray();  // "eat" -> ['e','a','t']
        Array.Sort(chars);             // ['e','a','t'] -> ['a','e','t']
        string key = new string(chars); // ['a','e','t'] -> "aet"

        // Add to group (create if first anagram with this key)
        if (!groups.ContainsKey(key))
            groups[key] = new List<string>();
        groups[key].Add(s);
    }

    // Return all groups as list of lists
    return groups.Values.ToList<IList<string>>();
}
```

### First Unique Character

```csharp
int FirstUniqChar(string s)
{
    var freq = new Dictionary<char, int>();

    foreach (char c in s)
        freq[c] = freq.GetValueOrDefault(c) + 1;

    for (int i = 0; i < s.Length; i++)
    {
        if (freq[s[i]] == 1)
            return i;
    }

    return -1;
}
```

### Longest Consecutive Sequence

Find the longest sequence of consecutive *values* (not array positions).
`[100, 4, 200, 1, 3, 2]` → 4 (the sequence 1-2-3-4, even though they're scattered in the array)

```csharp
// O(n) using HashSet - each number visited at most twice (once in loop, once in while)
int LongestConsecutive(int[] nums)
{
    // Put all numbers in set for O(1) lookup
    var set = new HashSet<int>(nums);
    int longest = 0;

    foreach (int num in set)
    {
        // Key insight: only start counting if this is the START of a sequence
        // i.e., there's no (num - 1) in the set
        // This ensures we count each sequence exactly once
        if (!set.Contains(num - 1))
        {
            // This is a sequence start - count how far it goes
            int current = num;
            int length = 1;

            // Keep extending while next consecutive number exists
            while (set.Contains(current + 1))
            {
                current++;
                length++;
            }

            longest = Math.Max(longest, length);
        }
        // If num - 1 exists, skip - we'll count this number when we start from sequence beginning
    }

    return longest;
}
```

---

## Interview Tips

1. **Default to hash-based for lookups**:
   > "My first instinct for O(1) lookup is a Dictionary or HashSet."

2. **Explain the trade-off**:
   > "Hash-based gives O(1) average but uses O(n) space. If memory is constrained, I might sort and binary search instead."

3. **Know when ordering matters**:
   > "I need the keys in sorted order, so I'll use SortedDictionary even though it's O(log n) instead of O(1)."

4. **GetValueOrDefault pattern**:
   ```csharp
   // Clean frequency counting
   freq[c] = freq.GetValueOrDefault(c) + 1;
   ```

5. **TryGetValue for safety**:
   > "I use TryGetValue to avoid KeyNotFoundException and the double-lookup of ContainsKey + indexer."

6. **Custom equality**:
   > "If I'm using a custom type as a dictionary key, I need to override GetHashCode and Equals consistently."
