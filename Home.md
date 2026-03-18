# TARS -- Thinking, Acting, Reasoning System

TARS is a modular, self-improving AI agent framework built in **F#**. It combines neuro-symbolic reasoning, multi-agent orchestration, probabilistic grammars, and a closed-loop evolution pipeline.

> *LLMs as stochastic generators + Symbolic systems as memory, law, and self-control.*

## What TARS Does

- **Agent orchestration** -- Declarative agent definitions (Markdown + YAML frontmatter) loaded from disk, with a cortex layer for pattern selection and WoT (Workflow of Thought) execution
- **Self-improvement** -- A closed-loop evolution pipeline: `evolve` runs benchmarks, extracts insights, promotes successful patterns, indexes them, and feeds them back into agent selection
- **Probabilistic grammars** -- Constrained decoding using EBNF grammars so LLM output conforms to expected schemas
- **Knowledge management** -- Vector store, temporal knowledge graph, and symbolic reflection for persistent agent memory
- **MCP server** -- 150+ tools exposed via Model Context Protocol for use in Claude Code, VS Code, and other MCP clients
- **AI Functions** -- LLM-evaluated functions with typed I/O and post-condition validation (inspired by Strands Agents)

## Quick Start

```bash
cd v2
dotnet build
dotnet test          # ~820 tests passing
dotnet run --project src/Tars.Interface.Cli -- chat
```

See [[Getting Started]] for full setup instructions.

## Ecosystem

TARS is part of a three-repo ecosystem connected via MCP/CLI bridges:

| Repo | Language | Purpose |
|------|----------|---------|
| **TARS** (this repo) | F# | Agent system, reasoning, self-improvement |
| **[ix](https://github.com/GuitarAlchemist/ix)** | Rust | Machine forge -- MCTS, ML pipeline, skill engine |
| **[GA](https://github.com/GuitarAlchemist/ga)** | .NET/C# | Guitar Alchemist -- music theory domain |

All three repos are governed by the **[Demerzel](https://github.com/GuitarAlchemist/Demerzel)** governance framework. See [[Governance]] for details.

## Wiki Contents

- [[Home]] -- This page
- [[Architecture]] -- System structure, layers, key components
- [[Grammars]] -- Probabilistic grammars, constrained decoding, governance artifact generation
- [[Governance]] -- Demerzel constitutional hierarchy, tetravalent logic
- [[Getting Started]] -- Clone, build, contribute
