Download and run the latest installer of **Which for .NET** from the GitHub releases:  
[https://github.com/cedx/which.net/releases/latest](https://github.com/cedx/which.net/releases/latest)

Then, in a terminal, invoke the `Belin.Which` executable to find the instances of an executable command:

```shell
$ Belin.Which --help

Description:
  Find the instances of an executable in the system path.

Usage:
  Belin.Which <command> [options]

Arguments:
  <command>  The name of the executable to find.

Options:
  -?, -h, --help  Show help and usage information
  --version       Show version information
  -a, --all       List all executable instances found (instead of just the first one).
  -s, --silent    Silence the output, just return the exit code (0 if any executable is found, otherwise 404).
```

For example:

```shell
Belin.Which dotnet
# /usr/bin/dotnet

Belin.Which --all dotnet
# /usr/bin/dotnet
# /usr/local/bin/dotnet
```