# Concurrency & Async

For senior/backend roles, expect questions about async programming, threading, and concurrent collections.

## Async/Await Fundamentals

### The Basics

```csharp
// Async method signature
async Task<string> FetchDataAsync(string url)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url);
}

// Calling async methods
string result = await FetchDataAsync("https://api.example.com");

// Fire and forget (rarely appropriate)
_ = DoSomethingAsync();  // Discards Task, no await
```

### Key Concepts

1. **`async`**: Marks a method as asynchronous, enables `await`
2. **`await`**: Suspends execution until the Task completes
3. **`Task`**: Represents an asynchronous operation
4. **`Task<T>`**: Async operation that returns a value

### What Happens When You Await

```csharp
async Task ExampleAsync()
{
    Console.WriteLine("Before await");  // Runs on original thread

    await Task.Delay(1000);             // Suspends here

    Console.WriteLine("After await");   // May run on different thread
}
```

- Code before `await` runs synchronously
- At `await`, control returns to caller if Task isn't complete
- After Task completes, execution resumes (possibly on different thread)

### Common Patterns

```csharp
// Wait for multiple tasks
var task1 = FetchDataAsync("url1");
var task2 = FetchDataAsync("url2");
string[] results = await Task.WhenAll(task1, task2);

// Wait for first to complete
Task<string> firstDone = await Task.WhenAny(task1, task2);

// Timeout pattern
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
try
{
    await DoWorkAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Timed out");
}
```

---

## Task vs Thread

### Thread

- OS-level construct
- Expensive to create (~1MB stack)
- Directly maps to CPU execution

```csharp
// Creating a thread (rarely do this directly)
var thread = new Thread(() => Console.WriteLine("On thread"));
thread.Start();
thread.Join();  // Wait for completion
```

### Task

- Higher-level abstraction over threads
- Uses ThreadPool for efficiency
- Supports async/await

```csharp
// Creating tasks
Task task = Task.Run(() => Console.WriteLine("On thread pool"));

Task<int> taskWithResult = Task.Run(() => ComputeValue());
int result = await taskWithResult;

// Task.FromResult for already-computed values
Task<int> completedTask = Task.FromResult(42);
```

### ThreadPool

- Manages a pool of reusable threads
- `Task.Run` schedules work on the pool
- Avoids thread creation overhead

```csharp
// Explicitly queue to ThreadPool (prefer Task.Run instead - see below)
ThreadPool.QueueUserWorkItem(_ => DoWork());
```

### Why Prefer Task.Run Over Alternatives

**`Task.Run` vs `new Thread`:**
- `new Thread` creates an OS thread (~1MB stack overhead each time)
- `Task.Run` reuses threads from the ThreadPool (amortized cost)
- `Task.Run` returns a `Task` you can await, chain, and handle exceptions
- `new Thread` requires manual `Join()` and try/catch in the thread body

```csharp
// BAD: Creates new OS thread every time, no easy way to get result or exceptions
var thread = new Thread(() => {
    try { DoWork(); }
    catch (Exception ex) { /* How do you propagate this? */ }
});
thread.Start();
thread.Join();  // Blocks, can't await

// GOOD: Reuses threads, returns Task, exceptions propagate naturally
try
{
    await Task.Run(() => DoWork());
}
catch (Exception ex)
{
    // Exception from DoWork() surfaces here
}
```

**`Task.Run` vs `ThreadPool.QueueUserWorkItem`:**
- Both use the ThreadPool, but `Task.Run` returns a `Task`
- `Task` integrates with async/await, `WhenAll`, `WhenAny`, etc.
- `Task` has built-in exception handling and cancellation support

```csharp
// Harder to work with: fire-and-forget, no result, exceptions lost
ThreadPool.QueueUserWorkItem(_ => DoWork());

// Better: composable, awaitable, exception handling
Task task = Task.Run(() => DoWork());
await task;  // or Task.WhenAll(task1, task2), etc.
```

**When you might still use `new Thread`:**
- Long-running dedicated background threads (use `TaskCreationOptions.LongRunning`)
- Setting thread properties like `Name`, `Priority`, or `IsBackground`
- Very specific threading requirements (rare in modern code)

---

## Synchronization Primitives

### lock (Monitor)

Mutual exclusion - only one thread can enter at a time.

```csharp
private readonly object _lock = new object();
private int _counter;

void IncrementSafe()
{
    lock (_lock)
    {
        _counter++;
    }
}
```

**Rules:**
- Lock on a private, dedicated object
- Never lock on `this`, `Type`, or string literals
- Keep critical sections short

### SemaphoreSlim

Limits concurrent access to a resource.

```csharp
private readonly SemaphoreSlim _semaphore = new SemaphoreSlim(3);  // Max 3 concurrent

async Task AccessResourceAsync()
{
    await _semaphore.WaitAsync();
    try
    {
        await DoWorkAsync();
    }
    finally
    {
        _semaphore.Release();
    }
}
```

**Use cases:**
- Rate limiting
- Connection pooling
- Limiting parallel operations

### ReaderWriterLockSlim

Allows multiple readers OR a single writer (but not both). More efficient than `lock` when reads vastly outnumber writes.

**Why not just use `lock`?**
- `lock` allows only ONE thread at a time, period
- `ReaderWriterLockSlim` allows MANY readers simultaneously (reads don't conflict with each other)
- Only writes require exclusive access

**When to use:**
- Read-heavy workloads (caching, configuration, lookup tables)
- Writes are infrequent compared to reads
- Multiple threads need to read concurrently for performance

```csharp
private readonly ReaderWriterLockSlim _rwLock = new ReaderWriterLockSlim();
private Dictionary<string, int> _cache = new();

int Read(string key)
{
    // EnterReadLock: Multiple threads can hold read locks simultaneously
    // Blocks only if a write lock is held or waiting
    _rwLock.EnterReadLock();
    try
    {
        return _cache.TryGetValue(key, out int value) ? value : -1;
    }
    finally
    {
        // ALWAYS release in finally - if an exception occurs,
        // failing to release causes deadlocks
        _rwLock.ExitReadLock();
    }
}

void Write(string key, int value)
{
    // EnterWriteLock: Exclusive access - blocks until ALL readers exit
    // No other readers or writers can proceed while held
    _rwLock.EnterWriteLock();
    try
    {
        _cache[key] = value;
    }
    finally
    {
        // Release write lock so readers can proceed
        _rwLock.ExitWriteLock();
    }
}
```

**Important notes:**
- **Always use try/finally** - forgetting to release causes permanent deadlocks
- **Not async-compatible** - use `SemaphoreSlim` if you need async locking
- **Upgradeable locks** - `EnterUpgradeableReadLock()` lets you read, then upgrade to write without releasing

---

## Concurrent Collections

Thread-safe collections in `System.Collections.Concurrent`.

### ConcurrentDictionary<TKey, TValue>

```csharp
var dict = new ConcurrentDictionary<string, int>();

// Add or update atomically
dict.AddOrUpdate("key",
    addValue: 1,
    updateValueFactory: (key, oldValue) => oldValue + 1);

// Get or add atomically
int value = dict.GetOrAdd("key", k => ComputeValue(k));

// Try operations
bool added = dict.TryAdd("key", 42);
bool removed = dict.TryRemove("key", out int removedValue);
bool updated = dict.TryUpdate("key", newValue: 100, comparisonValue: 42);
```

### ConcurrentQueue<T>

```csharp
var queue = new ConcurrentQueue<WorkItem>();

// Producer
queue.Enqueue(new WorkItem());

// Consumer
if (queue.TryDequeue(out WorkItem item))
{
    Process(item);
}
```

### ConcurrentBag<T>

Unordered, thread-safe collection optimized for same-thread add/remove.

```csharp
var bag = new ConcurrentBag<int>();

bag.Add(1);
bag.Add(2);

if (bag.TryTake(out int item))
{
    // Got an item (no guaranteed order)
}
```

### BlockingCollection<T>

The classic producer-consumer pattern with built-in blocking and bounding. Wraps any `IProducerConsumerCollection<T>` (defaults to `ConcurrentQueue<T>`).

**Why use BlockingCollection instead of ConcurrentQueue?**
- `ConcurrentQueue.TryDequeue` returns immediately (non-blocking) - you'd need to spin/poll
- `BlockingCollection.Take` blocks until an item is available - no busy waiting
- Built-in bounded capacity prevents memory exhaustion from fast producers
- `GetConsumingEnumerable()` provides clean iteration that exits on completion

**When to use:**
- Background job processing (work queue)
- Pipeline stages (one thread produces, another consumes)
- Rate limiting via bounded capacity
- Any scenario where producers and consumers run at different speeds

```csharp
// Bounded collection - producers block when full (backpressure)
var collection = new BlockingCollection<WorkItem>(boundedCapacity: 100);

// PRODUCER THREAD(S)
// Add blocks if collection is at capacity - prevents memory blowup
collection.Add(new WorkItem());

// TryAdd with timeout - don't block forever
if (!collection.TryAdd(item, TimeSpan.FromSeconds(5)))
{
    Console.WriteLine("Queue full, item dropped");
}

// CONSUMER THREAD(S)
// GetConsumingEnumerable: blocks when empty, exits when CompleteAdding() called
foreach (var item in collection.GetConsumingEnumerable())
{
    Process(item);
}
// Loop exits cleanly when producer signals completion

// PRODUCER signals "I'm done adding"
collection.CompleteAdding();  // Consumers will drain remaining items then exit
```

**Complete producer-consumer example:**

```csharp
var queue = new BlockingCollection<int>(boundedCapacity: 10);

// Producer task
var producer = Task.Run(() =>
{
    for (int i = 0; i < 100; i++)
    {
        queue.Add(i);  // Blocks if 10 items already queued
        Console.WriteLine($"Produced: {i}");
    }
    queue.CompleteAdding();  // Signal no more items coming
});

// Consumer task
var consumer = Task.Run(() =>
{
    foreach (var item in queue.GetConsumingEnumerable())
    {
        Console.WriteLine($"Consumed: {item}");
        Thread.Sleep(100);  // Slow consumer - producer will block when full
    }
});

await Task.WhenAll(producer, consumer);
```

**Key methods:**
- `Add(item)` / `TryAdd(item, timeout)` - add item (blocks if full)
- `Take()` / `TryTake(out item, timeout)` - remove item (blocks if empty)
- `GetConsumingEnumerable()` - iterate and remove items until completed
- `CompleteAdding()` - signal no more items, consumers drain and exit

---

## Common Concurrency Issues

### Race Condition

Multiple threads access shared state without synchronization.

```csharp
// BAD: Race condition
private int _counter;
void Increment() => _counter++;  // Not atomic!

// GOOD: Use Interlocked
void IncrementSafe() => Interlocked.Increment(ref _counter);

// GOOD: Use lock
void IncrementWithLock()
{
    lock (_lock) { _counter++; }
}
```

### Deadlock

Two or more threads waiting for each other.

```csharp
// BAD: Potential deadlock
object lockA = new(), lockB = new();

// Thread 1
lock (lockA) { lock (lockB) { /* work */ } }

// Thread 2
lock (lockB) { lock (lockA) { /* work */ } }

// SOLUTION: Always acquire locks in the same order
```

### Async Deadlock (UI/ASP.NET)

```csharp
// BAD: Can deadlock in UI/old ASP.NET
public string GetData()
{
    return GetDataAsync().Result;  // Blocks on async
}

// GOOD: Async all the way
public async Task<string> GetDataAsync()
{
    return await FetchDataAsync();
}

// If you must block, use ConfigureAwait(false)
public string GetDataBlocking()
{
    return GetDataAsync().ConfigureAwait(false).GetAwaiter().GetResult();
}
```

---

## Parallel Programming

### Parallel.For / Parallel.ForEach

Data parallelism for CPU-bound work.

```csharp
// Parallel loop
Parallel.For(0, 100, i =>
{
    ProcessItem(i);
});

// Parallel foreach
Parallel.ForEach(items, item =>
{
    ProcessItem(item);
});

// With options
var options = new ParallelOptions { MaxDegreeOfParallelism = 4 };
Parallel.ForEach(items, options, item => ProcessItem(item));
```

### PLINQ (Parallel LINQ)

```csharp
var results = data
    .AsParallel()
    .WithDegreeOfParallelism(4)
    .Where(x => x.IsValid)
    .Select(x => Process(x))
    .ToList();
```

**When to use:**
- CPU-bound operations
- Large datasets
- Independent operations (no shared state)

**When NOT to use:**
- I/O-bound operations (use async instead)
- Small datasets (overhead exceeds benefit)
- Operations with side effects or shared state

---

## Cancellation

### CancellationToken Pattern

```csharp
async Task DoWorkAsync(CancellationToken cancellationToken)
{
    for (int i = 0; i < 100; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();

        await Task.Delay(100, cancellationToken);
        ProcessItem(i);
    }
}

// Usage
var cts = new CancellationTokenSource();

// Cancel after timeout
cts.CancelAfter(TimeSpan.FromSeconds(30));

// Or cancel manually
cts.Cancel();

try
{
    await DoWorkAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operation was cancelled");
}
```

---

## Choosing the Right Primitive

| Scenario | Solution |
|----------|----------|
| Simple mutual exclusion | `lock` |
| Async-compatible locking | `SemaphoreSlim(1, 1)` |
| Limit concurrent operations | `SemaphoreSlim(n)` |
| Many readers, few writers | `ReaderWriterLockSlim` |
| Thread-safe dictionary | `ConcurrentDictionary` |
| Producer-consumer queue | `BlockingCollection` or `Channel<T>` |
| Atomic increment/compare | `Interlocked` |
| CPU-bound parallelism | `Parallel.For` / PLINQ |
| I/O-bound concurrency | `async/await` |

---

## Interview Tips

1. **Know the difference**:
   > "async/await is for I/O-bound operations - it frees up threads while waiting. Parallel.For is for CPU-bound work - it uses multiple threads simultaneously."

2. **Explain deadlocks**:
   > "A deadlock occurs when two threads each hold a lock the other needs. The solution is to always acquire locks in a consistent order."

3. **Choose correctly**:
   > "For a cache with frequent reads and occasional writes, I'd use ConcurrentDictionary or ReaderWriterLockSlim."

4. **Cancellation pattern**:
   > "I'd accept a CancellationToken parameter and check it periodically, allowing graceful cancellation."

5. **Avoid blocking on async**:
   > "Calling .Result or .Wait() on a Task can cause deadlocks. It's better to be async all the way up."

6. **Thread safety**:
   > "Dictionary isn't thread-safe. For concurrent access, I'd use ConcurrentDictionary or wrap access with a lock."
