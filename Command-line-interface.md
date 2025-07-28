Download and run the latest installer of **Which for .NET** from the GitHub releases:  
[https://github.com/cedx/which.net/releases/latest](https://github.com/cedx/which.net/releases/latest)

Then use it to find the instances of an executable command:

```shell
$ dotnet Belin.Which.dll --help

Description:
  Find the instances of an executable in the system path.

Usage:
  Belin.Which <command> [options]

Arguments:
  <command>  The name of the executable to find.

Options:
  -a, --all       List all executable instances found (instead of just the first one).
  -s, --silent    Silence the output, just return the exit code (0 if any executable is found, otherwise 404).
  --version       Show version information
  -?, -h, --help  Show help and usage information
```

For example:

```shell
dotnet Belin.Which.dll dotnet
# /usr/bin/dotnet

dotnet Belin.Which.dll --all dotnet
# /usr/bin/dotnet
# /usr/local/bin/dotnet
```