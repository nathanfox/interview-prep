# Strings & Text Problems

String manipulation is extremely common in C# interviews. Know both the algorithms and the BCL tools.

## String Fundamentals in C#

### Immutability

Strings in C# are **immutable**. Every modification creates a new string.

```csharp
string s = "hello";
s += " world";  // Creates new string, original "hello" unchanged

// This is O(n²) for n concatenations!
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += i.ToString();  // Bad: creates 1000 strings
}
```

### StringBuilder for Efficient Concatenation

Use `StringBuilder` when building strings incrementally.

```csharp
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Append(i);  // O(1) amortized per append
}
string result = sb.ToString();  // O(n)
```

**Why O(1) amortized:** `StringBuilder` uses an internal `char[]` buffer that doubles when full (like `List<T>`). Most appends just copy into existing buffer space. Occasional resizes copy all characters, but averaged over n appends, each append costs O(1). Without `StringBuilder`, concatenating n strings costs O(n²) because each `+` creates a new string copying all previous characters.

```csharp

// Common operations
sb.Append("text");
sb.AppendLine("with newline");
sb.Insert(0, "prefix");
sb.Remove(0, 5);
sb.Replace("old", "new");
sb.Clear();
```

### Span<char> for High Performance

`Span<T>` is a stack-only struct that provides a view into contiguous memory without allocating. It can point to:
- Arrays
- Strings (via `ReadOnlySpan<char>`)
- Stack-allocated memory (`stackalloc`)
- Native memory

**Key benefits:**
- **No heap allocation** for slicing - `Slice()` just adjusts pointers
- **Zero-copy parsing** - extract substrings without creating new string objects
- **Unified API** - same code works with arrays, strings, and native buffers

```csharp
// Parsing without allocations
ReadOnlySpan<char> span = "hello world".AsSpan();
ReadOnlySpan<char> firstWord = span.Slice(0, 5);  // "hello", no allocation

// Stackalloc for small buffers (allocated on stack, not heap)
Span<char> buffer = stackalloc char[256];

// Parse CSV without allocations
ReadOnlySpan<char> line = "John,25,Engineer".AsSpan();
int firstComma = line.IndexOf(',');
ReadOnlySpan<char> name = line.Slice(0, firstComma);  // "John"
ReadOnlySpan<char> rest = line.Slice(firstComma + 1); // "25,Engineer"

// Convert span back to string when needed (allocates)
string nameStr = name.ToString();
```

**Stack vs Heap allocation with Span:**

| Aspect | Stack (`stackalloc`) | Heap (`new`) |
|--------|---------------------|--------------|
| Allocation | Instant (moves stack pointer) | GC managed |
| Deallocation | Automatic on method return | GC collection |
| Size limit | ~1MB (default stack size) | Large |
| Lifetime | Current method only | Until unreachable |

```csharp
// Common pattern: stack for small, heap for large
Span<char> buffer = length <= 256
    ? stackalloc char[length]
    : new char[length];
```

**Limitations:**
- `Span<T>` is stack-only: can't store in fields, closures, or async methods
- Can't return `Span<T>` pointing to stack memory (compiler prevents this)
- Use `Memory<T>` when you need to store a slice on the heap or use in async code

---

## Common String Problems

### Anagram Detection

Two strings are anagrams if they contain the same characters with the same frequencies.

```csharp
// Approach 1: Sort and compare - O(n log n)
bool AreAnagramsSort(string s1, string s2)
{
    if (s1.Length != s2.Length) return false;

    var arr1 = s1.ToLower().ToCharArray();
    var arr2 = s2.ToLower().ToCharArray();
    Array.Sort(arr1);
    Array.Sort(arr2);

    return arr1.SequenceEqual(arr2);
}

// Approach 2: Character frequency - O(n)
bool AreAnagramsHash(string s1, string s2)
{
    if (s1.Length != s2.Length) return false;

    var freq = new Dictionary<char, int>();

    foreach (char c in s1.ToLower())
    {
        freq[c] = freq.GetValueOrDefault(c) + 1;
    }

    foreach (char c in s2.ToLower())
    {
        if (!freq.ContainsKey(c)) return false;
        freq[c]--;
        if (freq[c] < 0) return false;
    }

    return true;
}

// Approach 3: Array for known character set - O(n), less overhead
bool AreAnagramsArray(string s1, string s2)
{
    if (s1.Length != s2.Length) return false;

    int[] counts = new int[26];  // Assuming lowercase a-z

    foreach (char c in s1.ToLower())
        counts[c - 'a']++;

    foreach (char c in s2.ToLower())
    {
        counts[c - 'a']--;
        if (counts[c - 'a'] < 0) return false;
    }

    return true;
}
```

### Check for Unique Characters

Determine if a string has all unique characters.

```csharp
// HashSet approach - O(n) time, O(n) space
bool HasUniqueChars(string s)
{
    var seen = new HashSet<char>();
    foreach (char c in s)
    {
        if (!seen.Add(c))  // Add returns false if already exists
            return false;
    }
    return true;
}

// Bit vector for lowercase letters - O(n) time, O(1) space
bool HasUniqueCharsbit(string s)
{
    int checker = 0;
    foreach (char c in s.ToLower())
    {
        int bit = 1 << (c - 'a');
        if ((checker & bit) != 0) return false;
        checker |= bit;
    }
    return true;
}

// LINQ one-liner
bool HasUniqueCharsLinq(string s) => s.Distinct().Count() == s.Length;
```

### Palindrome Check

```csharp
// Two pointer approach - O(n) time, O(1) space
bool IsPalindrome(string s)
{
    int left = 0;
    int right = s.Length - 1;

    while (left < right)
    {
        if (s[left] != s[right])
            return false;
        left++;
        right--;
    }
    return true;
}

// Ignoring non-alphanumeric
bool IsPalindromeAlphanumeric(string s)
{
    int left = 0;
    int right = s.Length - 1;

    while (left < right)
    {
        while (left < right && !char.IsLetterOrDigit(s[left]))
            left++;
        while (left < right && !char.IsLetterOrDigit(s[right]))
            right--;

        if (char.ToLower(s[left]) != char.ToLower(s[right]))
            return false;

        left++;
        right--;
    }
    return true;
}

// LINQ approach (creates reversed copy)
bool IsPalindromeLinq(string s) => s.SequenceEqual(s.Reverse());
```

### Reverse Words in a String

```csharp
// Split, reverse, join
string ReverseWords(string s)
{
    var words = s.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    Array.Reverse(words);
    return string.Join(' ', words);
}

// LINQ approach
string ReverseWordsLinq(string s)
{
    return string.Join(' ',
        s.Split(' ', StringSplitOptions.RemoveEmptyEntries).Reverse());
}
```

### Character Frequency Count

```csharp
// Dictionary approach
Dictionary<char, int> GetFrequency(string s)
{
    var freq = new Dictionary<char, int>();
    foreach (char c in s)
    {
        freq[c] = freq.GetValueOrDefault(c) + 1;
    }
    return freq;
}

// LINQ approach
var freq = s.GroupBy(c => c)
            .ToDictionary(g => g.Key, g => g.Count());

// Most frequent character
char mostFrequent = s.GroupBy(c => c)
                     .OrderByDescending(g => g.Count())
                     .First()
                     .Key;
```

### First Non-Repeating Character

```csharp
char? FirstNonRepeating(string s)
{
    var freq = new Dictionary<char, int>();

    foreach (char c in s)
        freq[c] = freq.GetValueOrDefault(c) + 1;

    foreach (char c in s)
    {
        if (freq[c] == 1)
            return c;
    }

    return null;
}

// LINQ
char? FirstNonRepeatingLinq(string s)
{
    return s.GroupBy(c => c)
            .Where(g => g.Count() == 1)
            .Select(g => (char?)g.Key)
            .FirstOrDefault();
}
```

---

## Substring Search Concepts

### Naive Search - O(n*m)

```csharp
int NaiveSearch(string text, string pattern)
{
    // Try each starting position in text
    for (int i = 0; i <= text.Length - pattern.Length; i++)
    {
        int j;
        // Compare pattern characters one by one
        for (j = 0; j < pattern.Length; j++)
        {
            if (text[i + j] != pattern[j])
                break;  // Mismatch - try next starting position
        }
        // If we matched all pattern characters, found it
        if (j == pattern.Length)
            return i;
    }
    return -1;  // Pattern not found
}
```

### Know These Exist (Conceptually)

- **KMP (Knuth-Morris-Pratt)**: O(n+m), precomputes a "failure function" that tells how far back to restart on mismatch—avoids re-checking already matched characters
- **Rabin-Karp**: O(n+m) average, computes hash of pattern, then "rolls" it through text—only does full comparison when hashes match. Great for multiple pattern search (same hash works for all)
- **Boyer-Moore**: Matches from end of pattern; on mismatch, skips ahead based on the mismatched character. Often sublinear in practice

In interviews, you rarely implement these. Know when to mention them:
> "Naive search is O(nm). If we're searching a huge string repeatedly, I'd consider KMP or Rabin-Karp, but for this problem `IndexOf` is sufficient."

### BCL String Methods

```csharp
string s = "Hello, World!";

// Searching
int index = s.IndexOf("World");           // 7
int lastIndex = s.LastIndexOf('o');       // 8
bool contains = s.Contains("World");       // true
bool starts = s.StartsWith("Hello");       // true
bool ends = s.EndsWith("!");               // true

// Extraction
string sub = s.Substring(0, 5);            // "Hello"
string sub2 = s[0..5];                     // "Hello" (range syntax)

// Manipulation
string[] parts = s.Split(',');             // ["Hello", " World!"]
string replaced = s.Replace("World", "C#"); // "Hello, C#!"
string trimmed = "  text  ".Trim();        // "text"
string upper = s.ToUpper();
string lower = s.ToLower();

// Joining
string joined = string.Join(", ", new[] { "a", "b", "c" });  // "a, b, c"
```

---

## .NET BCL String Tools

### String Methods Summary

| Method | Purpose | Complexity |
|--------|---------|------------|
| `IndexOf` | Find substring | O(n*m) worst |
| `Contains` | Check if contains | O(n*m) worst |
| `Split` | Tokenize | O(n) |
| `Join` | Combine strings | O(total length) |
| `Substring` | Extract portion | O(k) where k is length |
| `Replace` | Replace occurrences | O(n) |
| `Trim` | Remove whitespace | O(n) |
| `ToUpper/ToLower` | Case conversion | O(n) |

### Regular Expressions

For complex pattern matching:

```csharp
using System.Text.RegularExpressions;

// Check if matches
bool isMatch = Regex.IsMatch(input, @"^\d{3}-\d{4}$");

// Find matches
var matches = Regex.Matches(text, @"\b\w+@\w+\.\w+\b");
foreach (Match m in matches)
{
    Console.WriteLine(m.Value);
}

// Replace
string result = Regex.Replace(input, @"\s+", " ");

// Compiled regex for repeated use
var regex = new Regex(@"\d+", RegexOptions.Compiled);
```

**When to use regex vs manual parsing:**
- Simple patterns: Use string methods
- Complex patterns: Use regex
- Performance-critical: Consider manual parsing or `Span<T>`

---

## Interview Tips

1. **Clarify character set**: "Can I assume ASCII, or do I need to handle Unicode?"

   .NET strings are UTF-16 by default (`char` = 16-bit). For character counting:
   - **ASCII only** (a-z, A-Z, 0-9): `new int[128]`
   - **Extended ASCII**: `new int[256]`
   - **Full Unicode**: `Dictionary<char, int>` (most interview problems stick to ASCII)

2. **Mention immutability**: "Since strings are immutable in C#, I'll use StringBuilder for O(n) concatenation instead of O(n²)."

3. **Consider case sensitivity**: "Should the comparison be case-sensitive?"

4. **Know your options**:
   > "I could use a Dictionary for O(1) lookups, or an int[26] array if we're limited to lowercase letters - the array has less overhead."

5. **LINQ for clarity, loops for performance**:
   > "The LINQ solution is more readable, but if performance is critical, I'd use a loop to avoid delegate overhead."

6. **Space vs Time trade-offs**:
   > "The hash-based approach is O(n) time but O(k) space where k is the character set size."
