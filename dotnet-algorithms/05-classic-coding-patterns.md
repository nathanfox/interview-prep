# Classic Coding Patterns

These patterns appear repeatedly in coding interviews. Recognizing them quickly helps you solve problems efficiently.

## Two Pointers

Use two pointers moving toward each other or in the same direction to solve problems in O(n) time.

### Opposite Direction (Converging)

```csharp
// Two Sum II - sorted array
// Problem: Given a SORTED array, find two numbers that add up to target.
// Return their 1-indexed positions.
// Example: TwoSumSorted([2,7,11,15], 9) → [1,2] because 2+7=9
// Key insight: sorted means we can use two pointers instead of hash map
int[] TwoSumSorted(int[] numbers, int target)
{
    int left = 0;
    int right = numbers.Length - 1;

    while (left < right)
    {
        int sum = numbers[left] + numbers[right];

        if (sum == target)
            return new[] { left + 1, right + 1 };  // 1-indexed result
        else if (sum < target)
            left++;   // Need larger sum, move left pointer right
        else
            right--;  // Need smaller sum, move right pointer left
    }

    return Array.Empty<int>();
}

// Valid Palindrome
// Problem: Is the string a palindrome? Ignore non-alphanumeric chars, case-insensitive.
// Example: IsPalindrome("A man, a plan, a canal: Panama") → true
// Example: IsPalindrome("race a car") → false
// Compare from both ends, skipping non-alphanumeric characters
bool IsPalindrome(string s)
{
    int left = 0;
    int right = s.Length - 1;

    while (left < right)
    {
        // Skip non-alphanumeric from left
        while (left < right && !char.IsLetterOrDigit(s[left]))
            left++;
        // Skip non-alphanumeric from right
        while (left < right && !char.IsLetterOrDigit(s[right]))
            right--;

        // Compare characters (case-insensitive)
        if (char.ToLower(s[left]) != char.ToLower(s[right]))
            return false;

        left++;
        right--;
    }

    return true;  // All characters matched
}

// Container With Most Water
// Problem: Given heights of vertical lines, find two that form a container
// holding the most water. Area = width × min(height[left], height[right])
// Example: MaxArea([1,8,6,2,5,4,8,3,7]) → 49 (lines at index 1 and 8, height 7, width 7)
int MaxArea(int[] height)
{
    int left = 0, right = height.Length - 1;
    int maxArea = 0;

    while (left < right)
    {
        // Calculate area with current pointers
        int width = right - left;
        int h = Math.Min(height[left], height[right]);
        maxArea = Math.Max(maxArea, width * h);

        // Move the shorter line inward (can only potentially increase area)
        // Moving the taller line would only decrease width with no height gain
        if (height[left] < height[right])
            left++;
        else
            right--;
    }

    return maxArea;
}
```

### Same Direction (Fast/Slow)

```csharp
// Remove Duplicates from Sorted Array
// Problem: Remove duplicates IN-PLACE from sorted array. Return new length.
// The array is modified so unique elements are at the front.
// Example: RemoveDuplicates([1,1,2]) → 2, array becomes [1,2,_]
// Example: RemoveDuplicates([0,0,1,1,1,2,2,3,3,4]) → 5, array becomes [0,1,2,3,4,...]
// slow = position of last unique element, fast = scanner for new unique elements
int RemoveDuplicates(int[] nums)
{
    if (nums.Length == 0) return 0;

    int slow = 0;  // Points to last unique element

    for (int fast = 1; fast < nums.Length; fast++)
    {
        if (nums[fast] != nums[slow])
        {
            slow++;                  // Move slow to next position
            nums[slow] = nums[fast]; // Copy unique element
        }
        // If duplicate, fast moves but slow stays
    }

    return slow + 1;  // Length of unique portion
}

// Linked List Cycle Detection (Floyd's Tortoise and Hare)
// Problem: Does the linked list have a cycle (node pointing back to earlier node)?
// Example: 1→2→3→4→2 (4 points back to 2) → true
// Example: 1→2→3→null → false
// If there's a cycle, fast will eventually lap slow and they'll meet
bool HasCycle(ListNode head)
{
    var slow = head;  // Moves 1 step at a time
    var fast = head;  // Moves 2 steps at a time

    while (fast?.Next != null)  // fast can move at least one more step
    {
        slow = slow.Next;       // Tortoise: 1 step
        fast = fast.Next.Next;  // Hare: 2 steps

        if (slow == fast)       // They met - cycle exists!
            return true;
    }

    return false;  // fast reached end - no cycle
}

// Find Middle of Linked List
// Problem: Return the middle node of a linked list.
// Example: 1→2→3→4→5 → returns node with value 3
// Example: 1→2→3→4→5→6 → returns node with value 4 (second middle)
// When fast reaches end, slow is at middle (fast travels 2x speed)
ListNode FindMiddle(ListNode head)
{
    var slow = head;  // Will end up at middle
    var fast = head;  // Will end up at end

    while (fast?.Next != null)
    {
        slow = slow.Next;       // 1 step
        fast = fast.Next.Next;  // 2 steps
    }
    // Example: 1->2->3->4->5
    // fast: 1->3->5->null, slow: 1->2->3 ✓

    return slow;
}
```

---

## Sliding Window

Maintain a window of elements, expanding and contracting as needed. Great for substring/subarray problems.

### Fixed Size Window

```csharp
// Maximum Sum Subarray of Size K
// Problem: Find the maximum sum of any contiguous subarray of exactly size k.
// Example: MaxSumSubarray([2,1,5,1,3,2], 3) → 9 (subarray [5,1,3])
// Example: MaxSumSubarray([2,3,4,1,5], 2) → 7 (subarray [3,4])
// Slide a window of size k, tracking sum. Add new element, remove old - O(n)
int MaxSumSubarray(int[] nums, int k)
{
    int windowSum = 0;
    int maxSum = int.MinValue;

    for (int i = 0; i < nums.Length; i++)
    {
        windowSum += nums[i];  // Add element entering window

        if (i >= k - 1)  // Window is full (has k elements)
        {
            maxSum = Math.Max(maxSum, windowSum);
            windowSum -= nums[i - k + 1];  // Remove element leaving window
        }
        // Example k=3: indices [0,1,2], then [1,2,3], etc.
        // When i=2: window full, remove nums[0]
        // When i=3: window full, remove nums[1]
    }

    return maxSum;
}
```

### Variable Size Window

```csharp
// Longest Substring Without Repeating Characters
// Problem: Find length of longest substring with all unique characters.
// Example: LengthOfLongestSubstring("abcabcbb") → 3 ("abc")
// Example: LengthOfLongestSubstring("bbbbb") → 1 ("b")
// Example: LengthOfLongestSubstring("pwwkew") → 3 ("wke")
// Expand window with right pointer, shrink from left when duplicate found
int LengthOfLongestSubstring(string s)
{
    var seen = new Dictionary<char, int>();  // char -> last index where seen
    int maxLength = 0;
    int left = 0;  // Left edge of window

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];

        // If char was seen AND it's within current window
        if (seen.TryGetValue(c, out int lastIndex) && lastIndex >= left)
        {
            left = lastIndex + 1;  // Shrink window: skip past the duplicate
        }

        seen[c] = right;  // Update/record position of this char
        maxLength = Math.Max(maxLength, right - left + 1);  // Window size
    }
    // Example "abcab": at second 'a' (i=3), left jumps to 1
    // Window becomes "bca" then "cab"

    return maxLength;
}

// Minimum Window Substring
// Problem: Find smallest substring of s that contains ALL characters from t.
// Example: MinWindow("ADOBECODEBANC", "ABC") → "BANC"
// Example: MinWindow("a", "a") → "a"
// Example: MinWindow("a", "aa") → "" (not enough 'a's)
// Expand right to include chars, shrink left to minimize window size
string MinWindow(string s, string t)
{
    if (string.IsNullOrEmpty(s) || string.IsNullOrEmpty(t))
        return "";

    // Count required characters from t
    var required = new Dictionary<char, int>();
    foreach (char c in t)
        required[c] = required.GetValueOrDefault(c) + 1;

    var window = new Dictionary<char, int>();  // Chars in current window
    int have = 0;                // How many required chars we have enough of
    int need = required.Count;   // How many distinct chars we need
    int minLen = int.MaxValue;
    int minStart = 0;
    int left = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        window[c] = window.GetValueOrDefault(c) + 1;  // Add to window

        // If this char is required and we now have enough of it
        if (required.ContainsKey(c) && window[c] == required[c])
            have++;

        // While window contains all required chars, try to shrink
        while (have == need)
        {
            // Update minimum if current window is smaller
            if (right - left + 1 < minLen)
            {
                minLen = right - left + 1;
                minStart = left;
            }

            // Remove left char from window
            char leftChar = s[left];
            window[leftChar]--;

            // If we no longer have enough of this required char
            if (required.ContainsKey(leftChar) && window[leftChar] < required[leftChar])
                have--;

            left++;  // Shrink window
        }
    }

    return minLen == int.MaxValue ? "" : s.Substring(minStart, minLen);
}
```

---

## Prefix Sums

Precompute cumulative sums to answer range queries in O(1).

```csharp
// Build Prefix Sum Array
// Creates array where prefix[i] = sum of nums[0..i-1]
// Example: BuildPrefixSum([1,2,3,4]) → [0,1,3,6,10]
// prefix[0]=0, prefix[1]=1, prefix[2]=1+2=3, prefix[3]=1+2+3=6, etc.
int[] BuildPrefixSum(int[] nums)
{
    int[] prefix = new int[nums.Length + 1];  // One extra for prefix[0]=0

    for (int i = 0; i < nums.Length; i++)
    {
        prefix[i + 1] = prefix[i] + nums[i];  // Running sum
    }
    // nums:   [1, 2, 3, 4]
    // prefix: [0, 1, 3, 6, 10]

    return prefix;
}

// Range Sum Query - O(1) after O(n) preprocessing
// Problem: Given prefix array, find sum of nums[left..right] inclusive.
// Example: nums=[1,2,3,4], prefix=[0,1,3,6,10]
//          RangeSum(prefix, 1, 2) → 5 (nums[1]+nums[2] = 2+3)
int RangeSum(int[] prefix, int left, int right)
{
    return prefix[right + 1] - prefix[left];
}

// Subarray Sum Equals K
// Problem: Count how many contiguous subarrays sum to exactly k.
// Example: SubarraySum([1,1,1], 2) → 2 (subarrays [1,1] at indices 0-1 and 1-2)
// Example: SubarraySum([1,2,3], 3) → 2 (subarrays [1,2] and [3])
// Key insight: if prefix[j] - prefix[i] = k, then subarray [i+1..j] sums to k
int SubarraySum(int[] nums, int k)
{
    // Map: prefix sum -> count of times we've seen it
    var prefixCount = new Dictionary<int, int> { [0] = 1 };  // Empty prefix
    int sum = 0;   // Running prefix sum
    int count = 0; // Result: number of subarrays summing to k

    foreach (int num in nums)
    {
        sum += num;  // Current prefix sum

        // If (sum - k) was seen before, those positions are valid starts
        // Because: sum - (sum - k) = k
        if (prefixCount.TryGetValue(sum - k, out int c))
            count += c;

        // Record this prefix sum
        prefixCount[sum] = prefixCount.GetValueOrDefault(sum) + 1;
    }
    // Example: [1,1,1], k=2
    // sum=1: look for -1 (none), record 1
    // sum=2: look for 0 (found!), count=1, record 2
    // sum=3: look for 1 (found!), count=2, record 3

    return count;
}
```

---

## Sorting + Sweep (Intervals)

Sort intervals by start time, then process in order.

### Merge Intervals

```csharp
// Merge Intervals
// Problem: Given array of intervals, merge all overlapping intervals.
// Example: Merge([[1,3],[2,6],[8,10],[15,18]]) → [[1,6],[8,10],[15,18]]
// Example: Merge([[1,4],[4,5]]) → [[1,5]] (touching intervals merge)
// Sort by start time, then merge consecutive overlaps
int[][] Merge(int[][] intervals)
{
    if (intervals.Length == 0) return Array.Empty<int[]>();

    // Sort by start time - overlaps will be adjacent
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));

    var result = new List<int[]> { intervals[0] };  // Start with first

    foreach (var interval in intervals.Skip(1))
    {
        var last = result[^1];  // Last merged interval

        if (interval[0] <= last[1])  // Overlapping? (start <= previous end)
        {
            // Extend the end (don't add new interval)
            last[1] = Math.Max(last[1], interval[1]);
        }
        else
        {
            // Gap between intervals - add as new
            result.Add(interval);
        }
    }
    // Example: [[1,3],[2,6],[8,10]] → [[1,6],[8,10]]
    // [1,3] start, [2,6] overlaps (2<=3), extend to [1,6]
    // [8,10] no overlap (8>6), add new

    return result.ToArray();
}
```

### Insert Interval

```csharp
// Insert Interval
// Problem: Insert a new interval into sorted non-overlapping intervals,
// merging if necessary. Input intervals are already sorted and non-overlapping.
// Example: Insert([[1,3],[6,9]], [2,5]) → [[1,5],[6,9]]
// Example: Insert([[1,2],[3,5],[6,7],[8,10],[12,16]], [4,8]) → [[1,2],[3,10],[12,16]]
int[][] Insert(int[][] intervals, int[] newInterval)
{
    var result = new List<int[]>();
    int i = 0;

    // Phase 1: Add all intervals that end before newInterval starts
    // These can't overlap (their end < our start)
    while (i < intervals.Length && intervals[i][1] < newInterval[0])
    {
        result.Add(intervals[i]);
        i++;
    }

    // Phase 2: Merge all overlapping intervals into newInterval
    // Overlap condition: their start <= our end
    while (i < intervals.Length && intervals[i][0] <= newInterval[1])
    {
        // Expand newInterval to include the overlapping interval
        newInterval[0] = Math.Min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.Max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.Add(newInterval);  // Add the merged interval

    // Phase 3: Add all intervals that start after newInterval ends
    while (i < intervals.Length)
    {
        result.Add(intervals[i]);
        i++;
    }

    return result.ToArray();
}
```

### Meeting Rooms (Can Attend All?)

```csharp
// Meeting Rooms - Can Attend All?
// Problem: Given meeting time intervals, can a person attend ALL meetings?
// (i.e., are there any overlapping meetings?)
// Example: CanAttendMeetings([[0,30],[5,10],[15,20]]) → false (0-30 overlaps with others)
// Example: CanAttendMeetings([[7,10],[2,4]]) → true (no overlap)
bool CanAttendMeetings(int[][] intervals)
{
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));  // Sort by start

    for (int i = 1; i < intervals.Length; i++)
    {
        // Does this meeting start before the previous one ends?
        if (intervals[i][0] < intervals[i - 1][1])
            return false;  // Overlap - can't attend both
    }
    // Example: [[0,30],[5,10],[15,20]] sorted → [[0,30],[5,10],[15,20]]
    // [5,10] starts at 5, but [0,30] ends at 30 → 5 < 30 → overlap!

    return true;  // No overlaps found
}
```

---

## Greedy Algorithms

Make locally optimal choices hoping for global optimum. Key: prove the greedy choice is safe.

### Activity Selection / Interval Scheduling

```csharp
// Activity Selection / Maximum Non-Overlapping Intervals
// Problem: What's the maximum number of non-overlapping intervals you can select?
// Example: MaxNonOverlapping([[1,2],[2,3],[3,4],[1,3]]) → 3 (pick [1,2],[2,3],[3,4])
// Example: MaxNonOverlapping([[1,2],[1,2],[1,2]]) → 1 (all same, can only pick one)
// Greedy: always pick the interval that ends earliest (leaves most room for others)
int MaxNonOverlapping(int[][] intervals)
{
    if (intervals.Length == 0) return 0;

    // Sort by END time - key to greedy approach
    Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1]));

    int count = 1;                    // Take the first (earliest ending)
    int lastEnd = intervals[0][1];    // Track when our last selection ends

    for (int i = 1; i < intervals.Length; i++)
    {
        // Can we attend this? (starts after our last one ends)
        if (intervals[i][0] >= lastEnd)
        {
            count++;
            lastEnd = intervals[i][1];  // Update our schedule
        }
        // If overlaps, skip it (greedy: we already picked better)
    }
    // Example: [[1,2],[2,3],[3,4],[1,3]] sorted by end → [[1,2],[2,3],[1,3],[3,4]]
    // Pick [1,2], pick [2,3], skip [1,3] (overlaps), pick [3,4] → count=3

    return count;
}
```

### Jump Game

```csharp
// Jump Game - Can Reach End?
// Problem: Given array where nums[i] = max jump length from position i,
// can you reach the last index starting from index 0?
// Example: CanJump([2,3,1,1,4]) → true (jump 1→2→4 or many other ways)
// Example: CanJump([3,2,1,0,4]) → false (stuck at index 3, can't reach 4)
// Greedy: track the farthest position we can reach
bool CanJump(int[] nums)
{
    int maxReach = 0;  // Farthest index we can reach so far

    for (int i = 0; i < nums.Length; i++)
    {
        if (i > maxReach)      // Can't reach this position
            return false;

        maxReach = Math.Max(maxReach, i + nums[i]);  // Update farthest

        if (maxReach >= nums.Length - 1)  // Can reach end
            return true;
    }
    // Example: [2,3,1,1,4] → maxReach: 2, 4, done! ✓
    // Example: [3,2,1,0,4] → maxReach: 3, 3, 3, 3, stuck at i=4 but can't reach

    return true;
}

// Jump Game II - Minimum Jumps to Reach End
// Problem: What's the minimum number of jumps to reach the last index?
// Assume you can always reach the end.
// Example: MinJumps([2,3,1,1,4]) → 2 (jump to index 1, then jump to end)
// Example: MinJumps([2,3,0,1,4]) → 2
// BFS-like: explore all positions reachable in 1 jump, then 2 jumps, etc.
int MinJumps(int[] nums)
{
    if (nums.Length <= 1) return 0;

    int jumps = 0;       // Number of jumps taken
    int currentEnd = 0;  // End of current jump's reach
    int farthest = 0;    // Farthest we can reach with one more jump

    for (int i = 0; i < nums.Length - 1; i++)
    {
        farthest = Math.Max(farthest, i + nums[i]);  // Track best reach

        if (i == currentEnd)  // Reached end of current jump
        {
            jumps++;               // Must jump now
            currentEnd = farthest; // Next jump can reach this far
        }
    }
    // Example: [2,3,1,1,4]
    // i=0: farthest=2, i==currentEnd(0), jump! currentEnd=2
    // i=1: farthest=4, continue
    // i=2: farthest=4, i==currentEnd(2), jump! currentEnd=4
    // Done: 2 jumps

    return jumps;
}
```

---

## Dynamic Programming Basics

Break problems into overlapping subproblems. Two approaches:
- **Top-down**: Recursion with memoization
- **Bottom-up**: Iterative, building from base cases

### Fibonacci

```csharp
// Fibonacci - Top-down with Memoization
// Problem: Return the nth Fibonacci number. F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2)
// Example: FibMemo(5) → 5 (sequence: 0,1,1,2,3,5)
// Example: FibMemo(10) → 55
// Recursive but cache results to avoid recomputation
// Time: O(n), Space: O(n) for memo + O(n) call stack
int FibMemo(int n, Dictionary<int, int> memo = null)
{
    memo ??= new Dictionary<int, int>();

    if (n <= 1) return n;  // Base cases: fib(0)=0, fib(1)=1
    if (memo.TryGetValue(n, out int cached)) return cached;  // Already computed?

    memo[n] = FibMemo(n - 1, memo) + FibMemo(n - 2, memo);  // Compute and store
    return memo[n];
}

// Fibonacci - Bottom-up Iterative
// Same problem, iterative approach. Build solution from base cases up.
// Time: O(n), Space: O(1) - only track last two values
int FibIterative(int n)
{
    if (n <= 1) return n;

    int prev2 = 0, prev1 = 1;  // fib(0), fib(1)

    for (int i = 2; i <= n; i++)
    {
        int current = prev1 + prev2;  // fib(i) = fib(i-1) + fib(i-2)
        prev2 = prev1;  // Shift window
        prev1 = current;
    }
    // Example n=5: 0,1 → 1,1 → 1,2 → 2,3 → 3,5 → return 5

    return prev1;
}
```

### Climbing Stairs

```csharp
// Climbing Stairs
// Problem: You can climb 1 or 2 steps at a time. How many distinct ways to reach step n?
// Example: ClimbStairs(2) → 2 (1+1 or 2)
// Example: ClimbStairs(3) → 3 (1+1+1, 1+2, 2+1)
// Example: ClimbStairs(4) → 5
// dp[i] = dp[i-1] + dp[i-2] — same recurrence as Fibonacci!
int ClimbStairs(int n)
{
    if (n <= 2) return n;  // 1 stair: 1 way, 2 stairs: 2 ways

    int prev2 = 1, prev1 = 2;  // ways(1), ways(2)

    for (int i = 3; i <= n; i++)
    {
        int current = prev1 + prev2;  // ways(i) = ways(i-1) + ways(i-2)
        prev2 = prev1;
        prev1 = current;
    }
    // Example n=4: 1,2 → 2,3 → 3,5 → return 5 ways

    return prev1;
}
```

### Coin Change

```csharp
// Coin Change
// Problem: Given coin denominations, find minimum coins needed to make amount.
// Return -1 if impossible.
// Example: CoinChange([1,2,5], 11) → 3 (5+5+1)
// Example: CoinChange([2], 3) → -1 (can't make 3 with only 2s)
// Example: CoinChange([1], 0) → 0
// dp[i] = min coins to make amount i. For each amount, try each coin.
int CoinChange(int[] coins, int amount)
{
    int[] dp = new int[amount + 1];
    Array.Fill(dp, amount + 1);  // Initialize to "impossible" (more than max coins)
    dp[0] = 0;  // Base case: 0 coins for amount 0

    for (int i = 1; i <= amount; i++)
    {
        foreach (int coin in coins)
        {
            if (coin <= i)  // Can use this coin?
            {
                // dp[i-coin] + 1 = use this coin + best way to make remainder
                dp[i] = Math.Min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    // Example: coins=[1,2,5], amount=11
    // dp[11] = min(dp[10]+1, dp[9]+1, dp[6]+1) = min(3,4,2) = 2+1 = 3
    // Answer: 5+5+1 = 3 coins

    return dp[amount] > amount ? -1 : dp[amount];  // -1 if impossible
}
```

### Longest Increasing Subsequence

```csharp
// Longest Increasing Subsequence (LIS)
// Problem: Find length of longest strictly increasing subsequence.
// Subsequence doesn't need to be contiguous, just maintain relative order.
// Example: LengthOfLIS([10,9,2,5,3,7,101,18]) → 4 (e.g., [2,3,7,101] or [2,5,7,18])
// Example: LengthOfLIS([0,1,0,3,2,3]) → 4 ([0,1,2,3])
// Example: LengthOfLIS([7,7,7,7]) → 1 (strictly increasing, so just one 7)
// O(n²) DP: dp[i] = length of LIS ending at index i
int LengthOfLIS(int[] nums)
{
    int[] dp = new int[nums.Length];
    Array.Fill(dp, 1);  // Every element is a LIS of length 1 by itself

    int maxLength = 1;

    for (int i = 1; i < nums.Length; i++)
    {
        for (int j = 0; j < i; j++)  // Check all previous elements
        {
            if (nums[j] < nums[i])  // Can extend LIS ending at j
            {
                dp[i] = Math.Max(dp[i], dp[j] + 1);  // Take best extension
            }
        }
        maxLength = Math.Max(maxLength, dp[i]);
    }
    // Example: [10,9,2,5,3,7,101,18]
    // dp: [1,1,1,2,2,3,4,4]
    // LIS: 2,3,7,101 or 2,5,7,101 → length 4

    return maxLength;
}
```

### House Robber

```csharp
// House Robber
// Problem: Rob houses along a street. Can't rob two adjacent houses (alarm triggers).
// What's the maximum money you can rob?
// Example: Rob([1,2,3,1]) → 4 (rob house 0 and 2: 1+3)
// Example: Rob([2,7,9,3,1]) → 12 (rob houses 0,2,4: 2+9+1)
// At each house: skip it (keep prev1) or rob it (prev2 + this house)
int Rob(int[] nums)
{
    if (nums.Length == 0) return 0;
    if (nums.Length == 1) return nums[0];

    int prev2 = 0;  // Max if we're 2 houses back
    int prev1 = 0;  // Max if we're 1 house back

    foreach (int num in nums)
    {
        // Either skip this house (prev1) or rob it (prev2 + num)
        int current = Math.Max(prev1, prev2 + num);
        prev2 = prev1;  // Shift window
        prev1 = current;
    }
    // Example: [2,7,9,3,1]
    // 2: max(0, 0+2)=2
    // 7: max(2, 0+7)=7
    // 9: max(7, 2+9)=11
    // 3: max(11, 7+3)=11
    // 1: max(11, 11+1)=12 → rob houses 2,9,1

    return prev1;
}
```

---

## Pattern Recognition Guide

| Problem Hint | Pattern to Try |
|--------------|----------------|
| "Sorted array" + "find pair" | Two pointers (converging) |
| "Remove duplicates in-place" | Two pointers (fast/slow) |
| "Longest/shortest substring" | Sliding window |
| "Contiguous subarray sum" | Sliding window or prefix sum |
| "Range sum queries" | Prefix sum |
| "Overlapping intervals" | Sort + sweep |
| "Schedule meetings/tasks" | Greedy (sort by end time) |
| "Minimum/maximum ways" | DP |
| "Can you reach...?" | DP or greedy |
| "Counting combinations" | DP |

---

## Interview Tips

1. **Identify the pattern first**:
   > "This looks like a sliding window problem since we're looking for the longest substring..."

2. **Start brute force**:
   > "The brute force is O(n²) checking all pairs, but I think we can use two pointers to get O(n)."

3. **Explain why greedy works**:
   > "Greedy works here because selecting the interval with the earliest end time leaves the most room for future intervals."

4. **DP recurrence**:
   > "The recurrence is dp[i] = max(dp[i-1], dp[i-2] + nums[i]) because at each house, we either skip it or rob it."

5. **Space optimization**:
   > "Since we only need the previous two values, I can reduce space from O(n) to O(1)."
