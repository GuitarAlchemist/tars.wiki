# Architecture

TARS is structured as a layered F# system. The active codebase lives in `v2/`, targeting .NET 10.0.

## High-Level Diagram

```
                    +---------------------------------------------+
                    |              CLI / MCP Server                |
                    +----------+--------------+-------------------+
                               |              |
                    +----------v------+  +----v-------------------+
                    |  Agent Cortex   |  |   WoT DSL Engine       |
                    |  (orchestrator) |  |  (.wot.trsx files)     |
                    +------+----------+  +--------+---------------+
                           |                      |
          +----------------+----------------------+
          |                |                      |
  +-------v-------+ +-----v-------+  +-----------v--------------+
  |  LLM Factory  | |  Evolution  |  |  Knowledge / Graph       |
  |  (providers)  | |  (promote,  |  |  (vector, temporal,      |
  |               | |   grammar)  |  |   symbolic)              |
  +---------------+ +-------------+  +------ -------------------+
```

## Layers

| Layer | Projects | Purpose |
|-------|----------|---------|
| **Core** | Tars.Kernel, Tars.Core, Tars.Security, Tars.Llm | Abstractions, event bus, LLM providers, credential vault |
| **Intelligence** | Tars.Cortex, Tars.Evolution, Tars.DSL, Tars.Symbolic | Agent brain, promotion pipeline, WoT compiler, reflection |
| **Knowledge** | Tars.Knowledge, Tars.Graph | Vector store, temporal knowledge graph, knowledge ledger |
| **Interface** | Tars.Interface.Cli, Tars.Interface.Ui, MCP Server | CLI commands, Blazor dashboard, MCP tool server |
| **Infrastructure** | Tars.Tools, Tars.Connectors, Tars.Sandbox | 90+ tools, external API connectors, Docker sandboxing |

## Key Projects

### Tars.Kernel
Core abstractions and event bus. The foundation that all other projects depend on.

### Tars.Core
Domain types and workflow engine. Defines the fundamental types used throughout the system.

### Tars.Cortex
The agent brain. Contains the PatternSelector (chooses reasoning strategies) and WoT agent (executes Workflow of Thought plans). This is where multi-agent orchestration happens.

### Tars.Evolution
The self-improvement engine. Manages the promotion pipeline, grammar governor, and pattern breeding. The `evolve` command runs benchmark loops that extract insights and promote successful patterns.

### Tars.DSL
WoT DSL parser and compiler. Parses `.wot.trsx` workflow files into executable plans. This is the primary workflow language (Metascript is frozen).

### Tars.Llm
LLM provider abstraction. Access LLMs via `LlmFactory.create(logger)` -- never instantiate providers directly. Supports constrained decoding with EBNF grammars.

### Tars.Knowledge
Vector store and knowledge ledger for persistent agent memory.

### Tars.Graph
Knowledge graph with temporal awareness. Supports contradiction detection across time.

### Tars.Symbolic
Symbolic reflection and Logical Program Analysis (LPA). Bridges symbolic reasoning with LLM-generated content.

### Tars.Tools
Tool registry and MCP tool adapter. Provides 150+ tools exposed via Model Context Protocol.

### Tars.Interface.Cli
CLI entry point. Each command lives in `src/Tars.Interface.Cli/Commands/`, routed from `Program.fs`.

## MCP Server

TARS exposes 150+ tools via Model Context Protocol:

| Category | Count | Highlights |
|----------|-------|------------|
| Code and F# | ~30 | `read_code`, `fsharp_compile`, `analyze_code`, `search_codebase` |
| Knowledge Graph | ~12 | `graph_add_node`, `graph_query`, `temporal_detect_contradictions` |
| Agent and Model | ~15 | `list_agents`, `delegate_task`, `switch_model`, `recommend_model` |
| Claude Code Bridge | 5 | `tars_compile_plan`, `tars_execute_step`, `tars_validate_step` |
| Probabilistic Grammar | 4 | `grammar_weights`, `grammar_update`, `grammar_evolve` |
| Pattern Library | 7 | `list_patterns`, `suggest_pattern`, `run_promotion_pipeline` |
| GA Trace Bridge | 4 | `ingest_ga_traces`, `ga_trace_stats`, `export_insights` |
| File, Web, Git, Utils | 60+ | `http_get`, `git_diff`, `run_command`, `search_web` |

## Key Conventions

- **F# throughout** -- functional-first, immutable types, `Result<>` for errors
- **LLM access**: Always use `LlmFactory.create(logger)` -- never instantiate providers directly
- **Agent definitions**: Markdown + YAML frontmatter in `agents/*.md`, loaded by `AgentRegistry`
- **Tests**: All in `tests/Tars.Tests/`, xUnit, with content fixtures copied via `.fsproj`
- **Warnings as errors**: `TreatWarningsAsErrors=true` (NU1608 exempted)
- **DSL**: WoT (`.wot.trsx`) is the primary workflow language; Metascript is frozen (no new features)

## Cross-Repo Bridges

- **ix integration**: AI Functions with ix post-conditions, enrichment, and scoring via `IxCaller` type
- **GA integration**: GA trace bridge ingests music theory traces from `~/.ga/traces/`
- **Filesystem bridges**: `~/.tars/promotion/index.json`, `~/.ga/traces/`, `~/.ga/agents/`
