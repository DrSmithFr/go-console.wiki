# go_console.Command

## Defined an entry point for multiples scripts

`go_console.Command` Provides an entry point for multiple scripts.
It allows you to define easily a group of scripts, but you MUST define Name and Runner for each `go_console.Script`.

> **Note:** The `go_console.Command` will automatically call the `go_console.Script.Build()` method when the script get invoked.

```go
package main

import (
  "fmt"
  "github.com/DrSmithFr/go-console"
  "github.com/DrSmithFr/go-console/input/argument"
  "github.com/DrSmithFr/go-console/input/option"
)

func main() {

  script := go_console.Command{
    Description: "This Command act as a group of command.",
    Scripts: []*go_console.Script{
      {
        Name:        "external",
        Description: "Print hello world form an external runner.",
        Arguments: []go_console.Argument{
          {
            Name:        "name",
            Value:       argument.Required | argument.List,
            Description: "The name of the user.",
          },
        },
        Runner: externalRunner,
      },
      {
        Name:        "internal",
        Description: "Print hello world form an internal runner.",
        Options: []go_console.Option{
          {
            Name:        "foo",
            Shortcut:    "f",
            Value:       option.None,
            Description: "The foo option.",
          },
        },
        Runner: func(cmd *go_console.Script) go_console.ExitCode {
          cmd.PrintTitle("Hello world! (internal runner)")
          cmd.PrintText("Hello world!")

          if option.Defined == cmd.Input.Option("foo") {
            cmd.PrintText("foo option is defined")
          }

          return go_console.ExitSuccess
        },
      },
    },
  }

  // This start the command logic.
  script.Run()
  // There must have no code after this line as script.run() call os.Exit() on completion.
}

func externalRunner(cmd *go_console.Script) go_console.ExitCode {
  cmd.PrintTitle("Hello world! (external runner)")

  name := cmd.Input.Argument("name")

  _, err := fmt.Fprintf(cmd, "Hello %s!", name)

  if err != nil {
    panic(err)
  }

  cmd.PrintText("Hello world!")

  return go_console.ExitSuccess
}
```

Calling a command without arguments (or with only --help) will display the help

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/command/command-help.png">
</p>

## Defined an entry point for multiples scripts using namespaces

Sometimes, you want to group your scripts by namespace because you have a lots of them and/or you want to avoid name collision.
You can do it by using the `go_console.Script.UseNamespace` property.

```go
package main

import (
  "fmt"
  "github.com/DrSmithFr/go-console"
)

func main() {

  script := go_console.Command{
    UseNamespace: true, // Enable namespace
    Description: "This Command act as a group of command.",
    Scripts: []*go_console.Script{
      {
        Name:        "app:user:create",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "app:user:promote",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "app:user:revoke",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "cache:clear",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "cache:warmup",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "database:create",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "database:drop",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "database:migration:migrate",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "server:start",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
      {
        Name:        "server:stop",
        Description: "Print hello world form an external runner.",
        Runner:      displayCommandName,
      },
    },
  }

  // This start the command logic.
  script.Run()
  // There must have no code after this line as script.run() call os.Exit() on completion.
}

func displayCommandName(cmd *go_console.Script) go_console.ExitCode {
  cmd.PrintTitle(fmt.Sprintf("Command %s", cmd.Name))
  return go_console.ExitSuccess
}
```

Calling the command without arguments (or with only --help) will display the help, sorted by namespace

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/command/command-with-namespace.png">
</p>

### Autocompletion when using namespaces

When using namespaces, the autocompletion feature is enable by default.
If autocomplete detect multiple possibilities, it will display them.

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/command/command-with-namespace-and-autocomplete.png">
</p>

Autocomplete works with namespaces, so it will autocomplete every part separated by `:`.
So, all the following commands are equivalents:

```bash
./command app:user:create
./command app:user:cr
./command app:us:cr
./command ap:us:cr
./command a:u:c
```

As long as the autocomplete can find a unique command, it will execute it.
