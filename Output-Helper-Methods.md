### Titling Methods

#### title()

It displays the given string as the command title. This method is meant to be used only once in a given command, but
nothing prevents you to use it repeatedly:

```go
cmd.PrintTitle("Lorem Ipsum Dolor Sit Amet")
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-title.png">
</p>

#### section()

It displays the given string as the title of some command section. This is only needed in complex commands which want to
better separate their contents:

```go
cmd.PrintSection("Lorem Ipsum Dolor Sit Amet")
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-section.png">
</p>

### Content Methods

#### text()

It displays the given string or array of strings as regular text. This is useful to render help messages and
instructions for the user running the command:

```go
// use simple strings for short messages
cmd.PrintText("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintTexts([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-text.png">
</p>

#### listing()

It displays an unordered list of elements passed as an array:

```go
cmd.PrintListing([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-listing.png">
</p>

#### newLine()

It displays a blank line in the command output. Although it may seem useful, most of the times you won't need it at all.
The reason is that every helper already adds their own blank lines, so you don't have to care about the vertical
spacing:

```go
// outputs a single blank line
cmd.PrintNewLine(1)

// outputs three consecutive blank lines
cmd.PrintNewLine(3)
```

### Admonition Methods

#### note()

It displays the given string or array of strings as a highlighted admonition. Use this helper sparingly to avoid
cluttering command's output:

```go
// use simple strings for short messages
cmd.PrintNote("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintNotes([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-note.png">
</p>

#### caution()

Similar to the note() helper, but the contents are more prominently highlighted. The resulting contents resemble an
error message, so you should avoid using this helper unless strictly necessary:

```go
// use simple strings for short messages
cmd.PrintCaution("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintCautions([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-caution.png">
</p>

### Result Methods

#### success()

It displays the given string or array of strings highlighted as a successful message (with a green background and the
\[OK] label). It's meant to be used once to display the final result of executing the given command, but you can use it
repeatedly during the execution of the command:

```go
// use simple strings for short messages
cmd.PrintSuccess("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintSuccesses([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-success.png">
</p>

#### warning()

It displays the given string or array of strings highlighted as a warning message (with a red background and the
\[WARNING] label). It's meant to be used once to display the final result of executing the given command, but you can
use it repeatedly during the execution of the command:

```go
// use simple strings for short messages
cmd.PrintWarning("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintWarnings([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-warning.png">
</p>

#### error()

It displays the given string or array of strings highlighted as an error message (with a red background and the \[ERROR]
label). It's meant to be used once to display the final result of executing the given command, but you can use it
repeatedly during the execution of the command:

```go
// use simple strings for short messages
cmd.PrintError("Lorem Ipsum Dolor Sit Amet, [...]")

// consider using arrays when displaying long messages
cmd.PrintErrors([]string{
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
  "Lorem Ipsum Dolor Sit Amet",
})
```

<p align="center">
    <img src="https://github.com/DrSmithFr/go-console/blob/master/docs/assets/example-style-error.png">
</p>