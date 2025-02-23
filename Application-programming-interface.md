This package provides the `Finder.Which(string command)` method, allowing to locate a command in the system path.

This function takes the name of the command to locate, and returns a `ResultSet` with the three following properties:

- `All` : get all instances of the searched command.
- `First` : get the first instance of the searched command.
- `Stream` : get a stream of instances of the searched command.

### string[] **All**
The `ResultSet.All` property returns a `Promise` that resolves with the absolute paths of all instances of an executable found in the system path.
If the executable could not be located, the promise rejects.

```cs
using static Belin.Which.Finder;
using System;

var paths = Which("foobar").All;
if (paths.Length == 0) Console.Error.WriteLine("The 'foobar' command cannot be found.");
else {
  Console.WriteLine("The 'foobar' command is available at these locations:");
  foreach (var path in paths) Console.WriteLine($"- {path}");
}
```

### string? **First**
The `ResultSet.First` property returns a `Promise` that resolves with the absolute path of the first instance of an executable found in the system path.
If the executable could not be located, the promise rejects.

```cs
using static Belin.Which.Finder;
using System;

// Finds the first instance of an executable.
var path = Which("foobar").First;
if (path is null) Console.Error.WriteLine("The 'foobar' command cannot be found.");
else Console.WriteLine($"The 'foobar' command is located at: {path}");
```

### IEnumerable&lt;string&gt; **Stream**
The `ResultSet.Stream` property returns an asynchronous generator that yields the absolute path of the instances of an executable found in the system path.

```cs
using static Belin.Which.Finder;
using System;

// Finds all instances of an executable and returns them one at a time.
Console.WriteLine("The 'foobar' command is available at these locations:");
foreach (var path in Which("foo").Stream) Console.WriteLine($"- {path}");
```

## Options
The behavior of the `which(command: string, options?: FinderOptions)` function can be customized using the following options.

### **extensions**: Array&lt;string&gt;
An array of strings specifying the list of executable file extensions.
On Windows, defaults to the list of extensions provided by the `PATHEXT` environment variable.

```cs
Which("foobar", {extensions: [".foo", ".exe", ".cmd"]});
```

> [!NOTE]
> The `extensions` option is only meaningful on the Windows platform,
> where the executability of a file is determined from its extension.

### **paths**: Array&lt;string&gt;
An array of strings specifying the system paths from which the given command will be searched.
Defaults to the list of directories provided by the `PATH` environment variable.

```cs
Which("foobar", {paths: ["/usr/local/bin", "/usr/bin"]});
```