# Debugging & Output Helpers

Tips for quick debugging output during coding practice and interviews.

## The Problem

`Console.WriteLine()` is verbose, and `ToString()` on objects just gives you the type name:

```csharp
var person = new { Name = "John", Age = 30 };
Console.WriteLine(person);  // "<>f__AnonymousType0`2[System.String,System.Int32]" - useless!
```

## Solution: Dumpify

[Dumpify](https://github.com/MoaidHathwormo/Dumpify) provides LINQPad-style `.Dump()` for console apps.

### Installation

```bash
dotnet add package Dumpify
```

### Usage

```csharp
using Dumpify;

// Any object
var person = new { Name = "John", Age = 30 };
person.Dump();              // Pretty printed with colors
person.Dump("Person");      // With label

// Collections
var list = new List<int> { 1, 2, 3 };
list.Dump("Numbers");

// Dictionaries
var dict = new Dictionary<string, int> { ["a"] = 1, ["b"] = 2 };
dict.Dump();

// Chainable - returns the object
var result = Solve(input).Dump("Result");
```

## Alternative: JSON Serialization

No dependencies needed - use `System.Text.Json`:

```csharp
using System.Text.Json;

static void D<T>(T obj, string label = "")
{
    var json = JsonSerializer.Serialize(obj, new JsonSerializerOptions
    {
        WriteIndented = true
    });
    Console.WriteLine(label == "" ? json : $"{label}: {json}");
}

// Usage
D(new { Name = "John", Items = new[] { 1, 2, 3 } }, "data");
```

## Minimal One-Liner for Collections

When you just need to see array/list contents:

```csharp
// Quick helper
static void P<T>(IEnumerable<T> e, string l = "") =>
    Console.WriteLine($"{(l == "" ? "" : $"{l}: ")}[{string.Join(", ", e)}]");

// Usage
P(new[] { 1, 2, 3 }, "arr");  // arr: [1, 2, 3]
```

## .NET CLI Quick Reference

### Create and Run a Console App

```bash
dotnet new console -n Practice
cd Practice
dotnet add package Dumpify
dotnet run
```

### Interactive C# REPL Options

Different environments have different REPL options. Here's what works where:

| Environment | Tool | Up-Arrow History | Install |
|-------------|------|------------------|---------|
| **Any OS** | `csharprepl` | ✅ Built-in | `dotnet tool install -g csharprepl` |
| **Windows** | `dotnet-script` | ✅ Built-in | `dotnet tool install -g dotnet-script` |
| **macOS/Linux** | `dotnet-script` + `rlwrap` | ✅ With wrapper | See below |
| **VS Code** | C# Dev Kit | ✅ Built-in | Interactive window |
| **Visual Studio** | C# Interactive | ✅ Built-in | View → Other Windows → C# Interactive |
| **LINQPad** | LINQPad | ✅ Built-in | Download from linqpad.net |

#### Recommended: CSharpRepl (works everywhere)

```bash
dotnet tool install -g csharprepl
csharprepl
```

Has syntax highlighting, tab completion, and up-arrow history on all platforms.

#### Alternative: dotnet-script

```bash
dotnet tool install -g dotnet-script
```

**On Windows:** Works with up-arrow out of the box.

**On macOS/Linux:** Needs `rlwrap` for command history:

```bash
# macOS
brew install rlwrap

# Linux (Debian/Ubuntu)
sudo apt install rlwrap
```

Then run with:

```bash
rlwrap --always-readline --no-children dotnet-script
```

Or add an alias to your shell config (`~/.zshrc` or `~/.bashrc`):

```bash
alias dotnet-script='rlwrap --always-readline --no-children dotnet-script'
```

#### Usage

```bash
# CSharpRepl
csharprepl

# dotnet-script REPL
dotnet-script

# Run a .csx script file
dotnet-script myfile.csx
```

#### Interview Prep Checklist

1. **Install `csharprepl`** globally as your portable fallback
2. **Know the `rlwrap` trick** for Unix systems if only `dotnet-script` is available
3. **Familiarize with VS/VS Code** interactive windows if IDE is provided

### Useful dotnet Commands

| Command | Description |
|---------|-------------|
| `dotnet new console -n Name` | Create console app |
| `dotnet new classlib -n Name` | Create class library |
| `dotnet add package PackageName` | Add NuGet package |
| `dotnet run` | Build and run |
| `dotnet build` | Build only |
| `dotnet test` | Run tests |
| `dotnet watch run` | Run with hot reload |

## Tips for Interview Practice

1. **Have a template ready** - Keep a console app with Dumpify pre-installed

2. **Use `.Dump()` liberally** - Visualize intermediate steps:
   ```csharp
   var sorted = nums.OrderBy(x => x).ToArray().Dump("Sorted");
   var grouped = items.GroupBy(x => x.Type).Dump("Groups");
   ```

3. **Dump before returning** - Chainable, so it doesn't change your code:
   ```csharp
   return result.Dump("Final answer");
   ```

4. **Label everything** - Makes output scannable:
   ```csharp
   left.Dump("left");
   right.Dump("right");
   merged.Dump("merged");
   ```
