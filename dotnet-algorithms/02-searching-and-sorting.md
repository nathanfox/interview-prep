# Searching & Sorting

Understanding search and sort algorithms is fundamental - both the theory and when to use .NET's built-in implementations.

## Searching Algorithms

### Linear Search - O(n)

Scan each element until you find the target. Works on unsorted data.

```csharp
// Manual implementation
int LinearSearch<T>(T[] array, T target) where T : IEquatable<T>
{
    for (int i = 0; i < array.Length; i++)
    {
        if (array[i].Equals(target))
            return i;
    }
    return -1;
}

// BCL equivalents
int index = Array.IndexOf(numbers, target);        // O(n)
int index = list.IndexOf(target);                  // O(n)
bool exists = list.Contains(target);               // O(n)
var item = list.Find(x => x.Name == "John");       // O(n)
```

**When to use:**
- Unsorted data
- Small collections
- One-time search (not worth sorting first)

### Binary Search - O(log n)

Divide and conquer on **sorted** data. Repeatedly halve the search space.

```csharp
// Manual implementation
int BinarySearch(int[] sorted, int target)
{
    int left = 0;
    int right = sorted.Length - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;  // Avoid overflow

        if (sorted[mid] == target)
            return mid;
        else if (sorted[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }

    return -1;  // Not found
}

// BCL equivalents
int index = Array.BinarySearch(sortedArray, target);
int index = sortedList.BinarySearch(target);

// Note: Returns negative value if not found
// The bitwise complement (~index) gives insertion point
if (index < 0)
{
    int insertionPoint = ~index;
}
```

**When to use:**
- Data is already sorted
- Multiple searches on same data (sort once, search many)
- Large datasets where O(log n) matters

### Hash-Based Lookup - O(1) Average

For repeated lookups, convert to a hash-based structure.

```csharp
// O(n) to build, O(1) per lookup
var set = new HashSet<int>(numbers);
bool exists = set.Contains(target);  // O(1)

var dict = numbers.ToDictionary(x => x.Id);
var item = dict[targetId];  // O(1)
```

**When to use:**
- Many lookups on the same data
- Don't need ordering
- Can afford O(n) space

---

## Sorting Algorithms

### Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

**Space complexity** = extra memory required beyond the input array:
- **O(1)** = in-place, only a few variables
- **O(log n)** = recursion stack depth (e.g., Quick Sort)
- **O(n)** = needs auxiliary array (e.g., Merge Sort)

**Stability** = preserves relative order of equal elements. Matters when sorting by multiple keys:
```csharp
// Sort employees by name, then by department
// Stable sort: employees with same department stay in name order
var sorted = employees
    .OrderBy(e => e.Name)        // First sort
    .ThenBy(e => e.Department);  // Stable: preserves name order within department
```
Unstable sorts (Quick Sort, Heap Sort) may reorder equal elements arbitrarily.

### Insertion Sort

Good for small or nearly-sorted arrays.

```csharp
void InsertionSort(int[] arr)
{
    for (int i = 1; i < arr.Length; i++)
    {
        int key = arr[i];
        int j = i - 1;

        while (j >= 0 && arr[j] > key)
        {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

**Characteristics:**
- O(n) on nearly sorted data
- In-place, stable
- Good for small n (often used as base case in hybrid sorts)

### Merge Sort

Divide-and-conquer, guaranteed O(n log n).

```csharp
void Merge(int[] arr, int left, int mid, int right)
{
    var leftArr = arr[left..(mid + 1)];
    var rightArr = arr[(mid + 1)..(right + 1)];

    int i = 0, j = 0, k = left;

    while (i < leftArr.Length && j < rightArr.Length)
    {
        if (leftArr[i] <= rightArr[j])
            arr[k++] = leftArr[i++];
        else
            arr[k++] = rightArr[j++];
    }

    while (i < leftArr.Length) arr[k++] = leftArr[i++];
    while (j < rightArr.Length) arr[k++] = rightArr[j++];
}

void MergeSort(int[] arr, int left, int right)
{
    if (left < right)
    {
        int mid = left + (right - left) / 2;
        MergeSort(arr, left, mid);
        MergeSort(arr, mid + 1, right);
        Merge(arr, left, mid, right);
    }
}

// Example usage
int[] arr = { 38, 27, 43, 3, 9, 82, 10 };
MergeSort(arr, 0, arr.Length - 1);
// arr is now { 3, 9, 10, 27, 38, 43, 82 }
```

**Characteristics:**
- Stable
- Guaranteed O(n log n) - good for worst-case guarantees
- Requires O(n) extra space
- Good for linked lists (no random access needed)

### Quick Sort

Fast in practice, but O(n²) worst case with bad pivot selection.

```csharp
int Partition(int[] arr, int low, int high)
{
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++)
    {
        if (arr[j] < pivot)
        {
            i++;
            (arr[i], arr[j]) = (arr[j], arr[i]);
        }
    }

    (arr[i + 1], arr[high]) = (arr[high], arr[i + 1]);
    return i + 1;
}

void QuickSort(int[] arr, int low, int high)
{
    if (low < high)
    {
        int pivot = Partition(arr, low, high);
        QuickSort(arr, low, pivot - 1);
        QuickSort(arr, pivot + 1, high);
    }
}

// Example usage
int[] arr = { 10, 7, 8, 9, 1, 5 };
QuickSort(arr, 0, arr.Length - 1);
// arr is now { 1, 5, 7, 8, 9, 10 }
```

**Characteristics:**
- Not stable
- In-place (O(log n) stack space)
- Cache-friendly (good locality)
- Worst case O(n²) with sorted input and naive pivot

### Heap Sort

Uses a binary heap. Guaranteed O(n log n) with O(1) space.

```csharp
void Heapify(int[] arr, int n, int i)
{
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest])
        largest = left;

    if (right < n && arr[right] > arr[largest])
        largest = right;

    if (largest != i)
    {
        (arr[i], arr[largest]) = (arr[largest], arr[i]);
        Heapify(arr, n, largest);
    }
}

void HeapSort(int[] arr)
{
    int n = arr.Length;

    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--)
        Heapify(arr, n, i);

    // Extract elements one by one
    for (int i = n - 1; i > 0; i--)
    {
        (arr[0], arr[i]) = (arr[i], arr[0]);
        Heapify(arr, i, 0);
    }
}

// Example usage
int[] arr = { 12, 11, 13, 5, 6, 7 };
HeapSort(arr);
// arr is now { 5, 6, 7, 11, 12, 13 }
```

**Characteristics:**
- Not stable
- In-place
- Guaranteed O(n log n)
- Poor cache locality

---

## .NET BCL Sorting

### Array.Sort and List<T>.Sort

.NET uses **Introsort** (introspective sort) since .NET Framework 4.5: a hybrid that adapts based on the data:

| Condition | Algorithm | Why |
|-----------|-----------|-----|
| Partition < 16 elements | Insertion Sort | Fast for small arrays, low overhead |
| Recursion depth > 2 × log(n) | Heap Sort | Avoids O(n²) worst case |
| Otherwise | Quick Sort | Fast average case |

This gives O(n log n) worst-case guarantee while maintaining QuickSort's typical speed.

```csharp
// Basic sorting
int[] numbers = { 5, 2, 8, 1, 9 };
Array.Sort(numbers);  // In-place

var list = new List<int> { 5, 2, 8, 1, 9 };
list.Sort();  // In-place

// Custom comparison
Array.Sort(numbers, (a, b) => b.CompareTo(a));  // Descending

// Sort by key
var people = new List<Person> { ... };
people.Sort((a, b) => a.Age.CompareTo(b.Age));

// Using IComparer<T>
Array.Sort(items, new CustomComparer());
```

### LINQ OrderBy

Uses a **stable QuickSort** variant (not Introsort). Stability is achieved by comparing original indices as a tiebreaker when keys are equal.

Creates a new sorted sequence (doesn't modify original).

```csharp
var sorted = numbers.OrderBy(x => x).ToList();
var descending = numbers.OrderByDescending(x => x).ToList();

// Multiple keys - works because OrderBy is stable
var result = people
    .OrderBy(p => p.LastName)
    .ThenBy(p => p.FirstName)
    .ToList();

// Custom comparer
var result = items.OrderBy(x => x.Name, StringComparer.OrdinalIgnoreCase);
```

**Key differences from Array.Sort / List.Sort:**

| | `Array.Sort` / `List.Sort` | `OrderBy` |
|---|---|---|
| Algorithm | Introsort | Stable QuickSort |
| Stable? | No | Yes |
| In-place? | Yes | No (returns new sequence) |
| Complexity | O(n log n) | O(n log n) |

---

## When to Use What

| Scenario | Approach |
|----------|----------|
| Sort once, use many times | `Array.Sort()` or `List.Sort()` |
| Need new sorted collection | LINQ `OrderBy().ToList()` |
| Need stable sort | LINQ `OrderBy` (stable) or custom merge sort |
| Single search in unsorted data | Linear scan or `Contains()` |
| Multiple searches | Sort + binary search, or use `HashSet`/`Dictionary` |
| Need ordered iteration | `SortedSet<T>` or `SortedDictionary<K,V>` |
| Find min/max repeatedly | `PriorityQueue<T, TPriority>` |

---

## Interview Tips

1. **Recognize the pattern**: "Given sorted input" → think binary search

2. **Know complexity trade-offs**:
   > "I could sort first in O(n log n) and then binary search in O(log n), or just linear search in O(n). If I'm searching multiple times, sorting pays off."

3. **Mention BCL in production**:
   > "In production, I'd use `Array.Sort()` which implements introsort - a hybrid that's O(n log n) average and avoids quicksort's worst case."

4. **Stability matters sometimes**:
   > "If I need to preserve original order for equal elements, I'd use LINQ's `OrderBy` which is stable, unlike `Array.Sort`."

5. **Space considerations**:
   > "Merge sort uses O(n) extra space, while quicksort is in-place with O(log n) stack space."
