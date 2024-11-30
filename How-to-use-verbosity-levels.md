Console commands have different verbosity levels, which determine the messages displayed in their output.
By default, commands display only the most useful messages,
but you can control their verbosity with the `--quiet|-q`, `--verbose|-v`, `--very-verbose|-vv`, `--debug|-vvv` options.

## Basic Usage

```go
package main

import (
  "github.com/DrSmithFr/go-console"
  "github.com/DrSmithFr/go-console/verbosity"
)

func main() {
  cmd := go_console.NewScript()

  if cmd.Verbosity() == verbosity.Verbose {
    cmd.PrintText("Lorem Ipsum Dolor Sit Amet")
  }

  // available methods: .IsQuiet(), .IsVerbose(), .IsVeryVerbose(), .IsDebug()
  if cmd.IsVeryVerbose() {
    cmd.PrintText("Lorem Ipsum Dolor Sit Amet")
  }

  // or using directly the output instance
  out := cmd.Output

  if out.Verbosity() == verbosity.Verbose {
    out.Println("Lorem Ipsum Dolor Sit Amet")
  }

  // available methods: .IsQuiet(), .IsVerbose(), .IsVeryVerbose(), .IsDebug()
  if out.IsVeryVerbose() {
    out.Println("Lorem Ipsum Dolor Sit Amet")
  }
}
```

When the quiet level is used, all output is suppressed as the default write() method returns without actually printing.
