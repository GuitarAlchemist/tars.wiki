# Grammars

TARS uses **probabilistic grammars** for constrained decoding — ensuring LLM output conforms to expected schemas and structural requirements.

## What Are Constrained Grammars?

When an LLM generates text, it produces tokens probabilistically. Without constraints, it can generate anything — valid or not. TARS uses EBNF (Extended Backus-Naur Form) grammars to **constrain the token space** so output is guaranteed to be structurally valid.

## Grammar Types

### EBNF Grammars

Standard EBNF grammars define valid output structures:

```ebnf
json_object ::= "{" ws members ws "}"
members     ::= pair ("," ws pair)*
pair        ::= string ws ":" ws value
value       ::= string | number | json_object | array | "true" | "false" | "null"
```

### GBNF Grammars

GBNF (Grammar BNF) is the format used by llama.cpp for grammar-constrained generation. TARS can emit GBNF for local model inference.

## Governance Grammars

TARS generates Demerzel governance artifacts using constrained grammars to ensure schema compliance:

### Governance Directive Grammar

```ebnf
directive     ::= "{" ws directive_fields ws "}"
directive_fields ::= id_field "," ws type_field "," ws from_field "," ws to_field "," ws priority_field "," ws subject_field "," ws requirements_field
id_field      ::= '"directive_id"' ws ":" ws string
type_field    ::= '"type"' ws ":" ws '"governance_directive"'
from_field    ::= '"from"' ws ":" ws '"demerzel"'
to_field      ::= '"to"' ws ":" ws target_repo
target_repo   ::= '"ix"' | '"tars"' | '"ga"'
priority_field ::= '"priority"' ws ":" ws priority_value
priority_value ::= '"P0"' | '"P1"' | '"P2"' | '"P3"'
```

### Compliance Report Grammar

```ebnf
compliance    ::= "{" ws report_fields ws "}"
report_fields ::= id_field "," ws directive_ref "," ws status_field "," ws evidence_field
status_field  ::= '"status"' ws ":" ws compliance_status
compliance_status ::= '"compliant"' | '"non_compliant"' | '"partial"' | '"not_applicable"'
evidence_field ::= '"evidence"' ws ":" ws "[" ws evidence_items ws "]"
```

### Belief Snapshot Grammar

```ebnf
belief_snapshot ::= "{" ws snapshot_fields ws "}"
snapshot_fields ::= repo_field "," ws timestamp_field "," ws beliefs_field
beliefs_field   ::= '"beliefs"' ws ":" ws "[" ws belief_items ws "]"
belief_item     ::= "{" ws proposition "," ws value_field "," ws confidence "}"
value_field     ::= '"value"' ws ":" ws tetra_value
tetra_value     ::= '"T"' | '"F"' | '"U"' | '"C"'
```

### PDCA State Grammar

```ebnf
pdca_state    ::= "{" ws pdca_fields ws "}"
pdca_fields   ::= name_field "," ws phase_field "," ws experiment_field
phase_field   ::= '"phase"' ws ":" ws phase_value
phase_value   ::= '"plan"' | '"do"' | '"check"' | '"act"'
experiment_field ::= '"experiment"' ws ":" ws ("true" | "false")
```

## Integration with Evolution Pipeline

The evolution pipeline uses grammars to:

1. **Generate structured insights** from benchmark results
2. **Produce valid agent definitions** (Markdown + YAML frontmatter)
3. **Create governance artifacts** that conform to Demerzel schemas
4. **Emit structured reports** for the knowledge graph

## Grammar Validation

All grammar-constrained output is validated against JSON schemas from `governance/demerzel/schemas/`. If validation fails:

1. The output is rejected
2. A `confidence_discomfort` signal is logged
3. The grammar is checked for completeness
4. Regeneration is attempted with tighter constraints

## Key Grammars in TARS

| Grammar | Location | Purpose |
|---------|----------|---------|
| Agent definition | `v2/grammars/` | Constrain agent YAML frontmatter |
| JSON output | Built-in | Ensure valid JSON from LLM |
| Governance artifacts | `v2/grammars/governance/` | Demerzel-compliant governance output |
| Benchmark results | `v2/grammars/` | Structured evolution pipeline output |
| WoT patterns | `v2/grammars/` | Valid Workflow of Thought patterns |

## References

- EBNF specification: ISO/IEC 14977
- llama.cpp GBNF: [grammars documentation](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)
- Demerzel schemas: `governance/demerzel/schemas/`
