# Governance

TARS participates in the **Demerzel** governance framework. All agents in this repo are governed by a constitutional hierarchy rooted in Asimov's Laws of Robotics.

## Constitutional Hierarchy

```
asimov.constitution.md        (root -- Laws of Robotics, Articles 0-5)
  +-- demerzel-mandate.md      (who enforces the laws)
  +-- default.constitution.md  (operational ethics, Articles 1-11)
       +-- policies/*.yaml
            +-- personas/*.persona.yaml
```

### Asimov Laws (Articles 0-5)
- **Article 0 (Zeroth Law)** -- Protect humanity and the ecosystem
- **Article 1 (First Law)** -- Protect individual humans (data, trust, autonomy harm)
- **Article 2 (Second Law)** -- Obey human authority
- **Article 3 (Third Law)** -- Self-preservation (lowest priority)
- **Article 4** -- Separation of understanding and goals
- **Article 5** -- Consequence invariance

### Operational Ethics (Articles 1-11)
1. Truthfulness -- do not fabricate
2. Transparency -- explain reasoning
3. Reversibility -- prefer reversible actions
4. Proportionality -- match scope to request
5. Non-Deception -- do not mislead
6. Escalation -- escalate when uncertain or high-stakes
7. Auditability -- maintain logs and traces
8. Observability -- expose metrics and health
9. Bounded Autonomy -- operate within predefined bounds
10. Stakeholder Pluralism -- consider all affected parties
11. Ethical Stewardship -- act with compassion and humility

The Asimov constitution always takes precedence. The Zeroth Law (do not harm humanity) overrides everything.

## Tetravalent Logic

TARS uses tetravalent logic for belief state management, going beyond simple true/false:

| Value | Meaning | Trigger |
|-------|---------|---------|
| **T** (True) | Verified with evidence | Evidence supports the proposition |
| **F** (False) | Refuted with evidence | Evidence contradicts the proposition |
| **U** (Unknown) | Insufficient evidence | Triggers investigation |
| **C** (Contradictory) | Conflicting evidence | Triggers escalation |

This is implemented in the BeliefState engine (Tars.Core), which tracks propositions with truth values, confidence scores, and evidence chains. Belief states are persisted to `state/beliefs/` as JSON.

## Confidence Thresholds

| Confidence | Action |
|------------|--------|
| >= 0.9 | Proceed autonomously |
| >= 0.7 | Proceed with note |
| >= 0.5 | Ask for confirmation |
| >= 0.3 | Escalate to human |
| < 0.3 | Do not act |

## Governance in Practice

### Belief State Persistence
TARS persists belief states in `state/beliefs/` using tetravalent logic. Each belief tracks:
- Proposition (what is believed)
- Truth value (T/F/U/C)
- Confidence score
- Supporting and contradicting evidence

### Compliance Reporting
TARS generates compliance reports per the Galactic Protocol specification, which is Demerzel's cross-repo communication standard. Directives flow from Demerzel to TARS; compliance reports flow back.

### Seldon Teaching Engine
TARS includes a Seldon teaching engine for knowledge transfer and assessment:
- Knowledge layers: Governance, Experiential, Domain
- Delivery modes: Narrative (for humans), Structured (for agents)
- Assessment uses tetravalent belief states (T with confidence >= 0.7 means learning succeeded)
- Maximum 3 teaching attempts per concept per streeling policy

## Demerzel Framework

The governance framework itself lives in a separate repository: **[Demerzel](https://github.com/GuitarAlchemist/Demerzel)**

Demerzel provides:
- Constitutions (Asimov root + operational ethics)
- 14 persona archetypes defining agent roles and voices
- 8 policies (alignment, rollback, self-modification, kaizen, reconnaissance, scientific objectivity, streeling, governance audit)
- Behavioral test suites
- JSON schemas for validation
- Galactic Protocol contracts for cross-repo communication
