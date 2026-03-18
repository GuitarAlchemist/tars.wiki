# Getting Started

## Prerequisites

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download)
- Git
- (Optional) Docker, for sandboxed execution and deployment
- (Optional) A running LLM provider (Ollama, OpenAI API, etc.)

## Clone and Build

```bash
git clone https://github.com/GuitarAlchemist/tars.git
cd tars/v2
dotnet build
```

**Important:** The active codebase lives in `v2/`, not the repo root. The root contains legacy code from earlier iterations.

## Run Tests

```bash
cd v2
dotnet test          # ~820 tests, 4 skipped (require Docker)
```

## Try It Out

### Interactive Chat

```bash
dotnet run --project src/Tars.Interface.Cli -- chat
```

### Agent-Based Reasoning

```bash
dotnet run --project src/Tars.Interface.Cli -- agent run "Explain photosynthesis step by step"
```

### Self-Improvement Loop

```bash
dotnet run --project src/Tars.Interface.Cli -- evolve --loop 3 --benchmark
```

### WoT Workflow Execution

```bash
dotnet run --project src/Tars.Interface.Cli -- wot <file.wot.trsx>
```

## CLI Command Reference

All commands are run from the `v2/` directory:

```bash
dotnet run --project src/Tars.Interface.Cli -- <command>
```

| Command | Purpose |
|---------|---------|
| `agent run` | Run a WoT agent with MAF orchestration |
| `evolve [--loop N] [--benchmark]` | Self-improvement loop |
| `benchmark code [run\|status\|report]` | F# coding benchmarks (19 problems) |
| `promote [status\|lineage\|run\|report]` | Promotion pipeline |
| `grammar [weights\|evolve\|search]` | Probabilistic grammar management |
| `mcp server` | Start MCP server (stdio) |
| `diag [reasoning\|health]` | Diagnostics |
| `chat` | Interactive chat |
| `wot <file.wot.trsx>` | Execute a WoT workflow |

## MCP Server Setup

To use TARS as an MCP tool server in Claude Code or VS Code:

```bash
dotnet run --project src/Tars.Interface.Cli -- mcp server
```

This exposes 150+ tools via the Model Context Protocol over stdio.

## Project Structure

```
v2/
  src/
    Tars.Kernel/          # Core abstractions, event bus
    Tars.Core/            # Domain types, workflow engine
    Tars.DSL/             # WoT DSL parser and compiler
    Tars.Llm/             # LLM providers, constrained decoding
    Tars.Cortex/          # Agent brain, pattern selection
    Tars.Evolution/       # Promotion pipeline, grammar governor
    Tars.Tools/           # Tool registry, MCP adapter
    Tars.Knowledge/       # Vector store, knowledge ledger
    Tars.Graph/           # Knowledge graph, temporal graph
    Tars.Symbolic/        # Symbolic reflection, LPA
    Tars.Security/        # Credential vault, policy engine
    Tars.Connectors/      # External service connectors
    Tars.Sandbox/         # Docker sandboxed execution
    Tars.Metascript/      # Legacy scripting (frozen)
    Tars.Interface.Cli/   # CLI entry point
    Tars.Interface.Ui/    # Blazor web UI (experimental)
  tests/Tars.Tests/       # xUnit test project
  agents/                 # Agent definitions (.md)
  grammars/               # EBNF grammars
  puzzles/                # WoT puzzle benchmarks
  docs/                   # Architecture and design docs
```

## Contributing

- All code is F# -- functional-first, immutable types, `Result<>` for errors
- Use `LlmFactory.create(logger)` for LLM access (never instantiate providers directly)
- Agent definitions go in `agents/*.md` with YAML frontmatter
- Tests go in `tests/Tars.Tests/`
- `TreatWarningsAsErrors=true` is enforced
- WoT (`.wot.trsx`) is the primary workflow language; Metascript is frozen

## Known Issues

- **NU1608**: FSharp.Core version mismatch (10.0.101 vs 10.0.104) -- suppressed, harmless
- **WDAC**: Windows Application Control may block `Tars.Tools.dll` -- tests guarded with `requireTools()`
- **`diag reasoning`** crashes without Postgres -- `evolve` handles it gracefully
