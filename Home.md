# RunesHela

**Treat the CLI as a compiler problem: one declaration, every artifact.**

RunesHela is a compile-time CLI framework for .NET. Declare commands as plain classes; the
compiler generates the parser, binder, router, help, shell completions, man pages, JSON Schema,
and MCP tools. Generated binding uses no reflection, the runtime has zero third-party
dependencies, and the hot path is allocation-free.

**Status:** v1.0.0 published on [NuGet.org](https://www.nuget.org/packages/RunesHela) and
GitHub Releases.

The canonical documentation is the [documentation site](https://karlmoriaty.github.io/RunesHela/),
built from the repository. This wiki holds short guides and recipes; when the two disagree, the
site and the source in `main` win.

## Install

```text
dotnet add package RunesHela --version 1.0.0
```

Target framework: `net10.0` (C# 14).

## Hello, world

```csharp
using RunesHela;

return RunesHelaApp.Run(args);

/// <summary>
/// Greets a person.
/// </summary>
/// <example>greet Ada --count 2</example>
[Command("greet", Description = "Greets a person.")]
public sealed class GreetCommand
{
    /// <summary>Person to greet.</summary>
    [Argument(0, Description = "Person to greet.")]
    public string Name { get; init; } = "world";

    /// <summary>Repeat count.</summary>
    [Option(Short = 'c', Description = "Repeat count.", Env = "APP_COUNT")]
    [Range(1, 5)]
    public int Count { get; init; } = 1;

    public int Run()
    {
        for (var i = 0; i < Count; i++)
        {
            Console.WriteLine("Hello, " + Name + "!");
        }

        return 0;
    }
}
```

No `partial`, interface, base class, or manual parser is required.

```text
app greet Ada --count 2
app greet --help
app greet --help --json
app describe
app schema
app mcp --manifest
```

## What gets generated

| Artifact | Command | Contents |
|---|---|---|
| Human help | `app --help`, `app <command> --help` | Usage, arguments, options, defaults, ENV, examples, exit codes |
| Machine help | `--help --json` | Stable JSON model for tools and agents |
| Full model | `app describe` | Every command, option, argument, default, ENV, config key, exit code |
| JSON Schema | `app schema` | Configuration schema (JSON Schema 2020-12) |
| Completions | `app completion bash\|zsh\|fish\|pwsh` | Static completion scripts; hidden `__complete` for dynamic candidates |
| Documentation | `app docs`, `app man` | Markdown and roff generated from the model |
| MCP | `app mcp --manifest`, `app mcp --stdio` | Tool manifest and JSON-RPC stdio server |

## Wiki contents

| Page | Contents |
|---|---|
| [Getting Started](Getting-Started) | Create a project, declare a command, run it, publish it |
| [Commands and Binding](Commands-and-Binding) | Attributes, naming rules, syntax, types, validation, filters |
| [Configuration](Configuration) | Precedence, environment conventions, JSON files, secrets |
| [Artifacts](Artifacts) | Help, JSON model, schema, completions, man pages, MCP manifest |
| [MCP and Agents](MCP-and-Agents) | Agent contract, stdio server, JSON-RPC shapes |
| [Errors and Exit Codes](Errors-and-Exit-Codes) | `RHL_*` runtime codes, exit-code matrix, `RHLxxx` diagnostics |
| [Performance and Native AOT](Performance-and-Native-AOT) | Benchmarks, budgets, AOT size numbers |
| [Migration](Migration) | From System.CommandLine, Spectre.Console.Cli, ConsoleAppFramework, hand-written `Main` |
| [Architecture](Architecture) | Design principles, generator pipeline, design documents |

## Repository links

- [Documentation site](https://karlmoriaty.github.io/RunesHela/)
- [Source code](https://github.com/karlmoriaty/RunesHela)
- [Changelog](https://github.com/karlmoriaty/RunesHela/blob/main/CHANGELOG.md)
- [Quickstart](https://github.com/karlmoriaty/RunesHela/blob/main/docs/quickstart.md)
- [Chinese README](https://github.com/karlmoriaty/RunesHela/blob/main/README.zh-CN.md)
