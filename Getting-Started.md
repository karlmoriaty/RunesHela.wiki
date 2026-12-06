# Getting Started

## 1. Create a project

```text
dotnet new console -n MyCli
cd MyCli
dotnet add package RunesHela
```

Until the package is published to your feed, use a local build:

```text
dotnet pack src/RunesHela/RunesHela.csproj -c Release -o artifacts/packages
dotnet add package RunesHela --source <repo>/artifacts/packages
```

## 2. Declare a command

```csharp
using RunesHela;

return RunesHelaApp.Run(args);

[Command("greet", Description = "Greets a person.")]
public sealed class GreetCommand
{
    /// <summary>Person to greet.</summary>
    [Argument(0, Description = "Person to greet.")]
    public string Name { get; init; } = "world";

    /// <summary>Repeat count.</summary>
    [Option(Short = 'c', Description = "Repeat count.", Env = "GREET_COUNT")]
    [Range(1, 5)]
    public int Count { get; init; } = 1;

    [Option(Description = "Uppercase the greeting.")]
    public bool Loud { get; init; }

    public void Run()
    {
        for (var i = 0; i < Count; i++)
        {
            var text = "Hello, " + Name + "!";
            Console.WriteLine(Loud ? text.ToUpperInvariant() : text);
        }
    }
}
```

The command class is also the settings object: no separate settings type, no `partial`,
no interface, no base class, and no manual parser.

## 3. Run it

```text
dotnet run -- greet Ada --count 2 --loud
dotnet run -- greet --help
dotnet run -- greet --help --json
dotnet run -- describe
dotnet run -- schema
dotnet run -- mcp --manifest
```

Conventions worth knowing on day one:

- Long option names are kebab-case versions of the property name; override with
  `[Option("name")]`.
- Booleans are flags, and `--no-loud` is generated automatically.
- Arrays accept repeated options and comma-separated values.
- `--` terminates option parsing.
- Exit codes: `0` success, `1` failure, `2` usage, `3` configuration.

## 4. Add configuration (optional)

```csharp
[assembly: RunesHelaConfigFile]

[Option(Description = "Target environment.", Config = "deploy.environment")]
public string Environment { get; init; } = "dev";
```

```json
{ "deploy": { "environment": "live" } }
```

Precedence is `CLI > environment > configuration file > property default`.
Use `--config <PATH>` or `RHL_CONFIG` for an explicit file; the attribute enables implicit
`appsettings.json` discovery in the current directory and `~/.config/<app>/`.

See [Configuration](Configuration) for the full contract.

## 5. Consume from an agent

```text
dotnet run -- mcp --stdio
```

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"greet","arguments":{"name":"Ada","count":2}}}
```

Destructive commands require `"yes": true`; the server never waits for interactive input.
See [MCP and Agents](MCP-and-Agents).

## 6. Publish Native AOT

```text
dotnet publish -c Release -r linux-x64 -p:PublishAot=true
```

The generated app has no runtime reflection and no third-party runtime dependencies. Check
[Performance and Native AOT](Performance-and-Native-AOT) for the current size measurement
before shipping size-sensitive tools.

## Next

- [Commands and Binding](Commands-and-Binding)
- [Artifacts](Artifacts)
- [Errors and Exit Codes](Errors-and-Exit-Codes)
