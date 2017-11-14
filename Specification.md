This specification does not describe the current state of the library, but where we want it to go.

* Example
  * Code
  * Definition
  * Execution
  * Help

## Example

### Code

```csharp
public sealed class FooSettings
{
    [Option("-f|--foo [VALUE]")]
    [Description("Sets the foo.")]
    public string Foo { get;set; }
}

public sealed class BarSettings
{
    [Option("-b|--bar <VALUE>")]
    [TypeConverter(typeof(BarConverter))]
    [Description("Resets the bar.")]
    public string Bar { get;set; }
}

public sealed class QuxSettings
{
    [Argument(0, "<VALUE>")]
    [DefaultValue(1)]
    [Description("The flux capacitor threshold.")]
    public int Qux { get;set; }
}

[Description("Quxxes the bar and foo")]
public sealed class QuxCommand : Command<QuxSettings>
{
    public int Execute(BazSettings settings)
    {
        return 0;
    }
}
```

### Definition

```csharp
var app = new CommandApp();
app.AddProxy<FooSettings>("foo", foo => 
{
    foo.SetDescription("Executes the foo.")
    foo.AddProxy<BarSettings>("bar", bar => 
    {
        bar.SetDescription("Performs the bar.")
        bar.AddCommand<QuxCommand>("qux");
    });
});

app.Run();
```

### Execution

```
> example.exe foo --foo=foo bar --bar "bar" qux 3

Foo=foo
Bar=bar
Qux=3
```

### Help

```
> example.exe

Usage: example.exe [command]

Commands:
  foo         Executes the foo.
```

```
> example.exe foo --help

Usage: example.exe foo [options] [command]

Options:
  -f|--foo [VALUE]    Sets the foo.

Commands:
  bar         Performs the bar
```

```
> example.exe foo bar --help

Usage: example.exe foo bar [options] [command]

Options:
  -b|--bar <VALUE>    Resets the bar (required).

Commands:
  qux         Quxxes the bar and foo
```

```
> example.exe foo bar qux --help

Usage: example.exe foo bar qux <QUX>

Arguments:
  <QUX>       The flux capacitor threshold (required).
```
