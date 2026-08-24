# Source Map

## Package authority

This package is a **CANDIDATE prompt-template family** created from the user-supplied `Agentic.zip`, `Guidelines.zip`, and `Methodologies(1).zip` reference corpora.

The supplied sources control the synthesis as follows.

## Governing template-contract source

### `Agentic.zip / PROMPT_TEMPLATE_STANDARD_v1.1_20260822/`

**Role:** governing reference for prompt-template identity, applicability, authority, routing, validation, lifecycle, and metadata.

Key retained principles:

- standardize the contract around a prompt template, not every task's internal method;
- methodologies are selectable approaches, not universal rules;
- route by semantic job;
- narrowest valid instrument wins;
- do not merge complete templates by default;
- declare use/do-not-use conditions;
- current examples/implementation are evidence, not automatic authority;
- completion and failure contracts must be observable;
- candidate templates require empirical use before canonical promotion.

## Guideline evidence

### `Guidelines.zip / Guidelines/README.md`

**Role:** category-definition evidence.

Defines Guidelines as cross-cutting guidance that can inform prompting, reasoning, review, and interaction without being a full standard or skill.

### `Guidelines.zip / Guidelines/Rigorous-Truth-Seeking.md`

**Role:** representative current Guideline example.

Observed useful structural patterns:

- core mission;
- grouped constraints/rules;
- domain/topic groupings;
- capabilities;
- tone/persona only when material;
- highlights and examples.

The authoring template preserves the idea of thematically grouped cross-cutting guidance but does not require every Guideline to contain capabilities, persona, or the same domain sections.

## Methodology evidence

### `Methodologies.zip / Guided_Autonomy_Prompting/GAP_Domain_Agnostic.md`
### `Methodologies.zip / Guided_Autonomy_Prompting/GAP_Physics.md`

**Role:** representative compact methodology examples.

Observed useful structural patterns:

- objective;
- core philosophy;
- rule of thumb;
- ordered prompt blueprint;
- reusable pattern;
- rationale.

**Not imported as canonical mechanism:** claims that the technique works by “activating chain of thought” or forcing an attention mechanism are not treated as established model-internal facts. The supplied Prompt Template Standard's own source map explicitly records those explanations as non-authoritative/scoped mechanisms. The new methodology template therefore asks for observable or source-supported rationale.

### `Methodologies.zip / Germinal_Theory/Emergence_Based_Design_AGENTS.md`

**Role:** representative comprehensive methodology / persistent-agent-method example.

Observed useful patterns:

- purpose and core stance;
- first obligation / observations;
- source and lineage preservation;
- invariants before mechanisms;
- boundaries;
- repair before replacement;
- explicit uncertainty;
- testing/documentation/naming/change discipline;
- anti-patterns;
- reporting and decision-record behavior;
- practical interpretation and final rule.

This example shows that a Methodology may be much richer than a fixed four-step blueprint.

### `Methodologies.zip / Cognitive/Cross-Modal_Experiential_Indexing_System_Executive_Specification.md`

**Role:** representative phased methodology/specification example.

Observed useful patterns:

- core proposition and target;
- schema/object model;
- ordered phases;
- hypotheses and evidence conditions;
- adaptive schema evolution;
- explicit separation of subjective coherence from independent validation.

This example supports the rule that phases should correspond to real dependencies/transformations rather than decorative decomposition.

## Supporting standards from Agentic.zip

### AI / Agent Interaction and Operating Standard v1.0.0

**Role:** supporting operating reference.

Retained principles include whole-task reconstruction, evidence-calibrated confidence, inspection before consequential action, semantic custody, tangible progress, verification before completion claims, and preservation of native distinctions.

### Documentation Standard v1.0.0

**Role:** supporting documentation-reference boundary.

Retained principles include distinction among canonical/current/history/evidence planes, clear document classes, provenance, and protection against snapshots or generated material becoming false authority.

### Engineering and Software Architecture Standard v1.0.0

**Role:** conditional supporting reference for engineering methodologies.

Retained only when the authored methodology concerns software/architecture. It is not embedded as a universal requirement for non-engineering methodologies.

### Research & Evidence Standard v1.0.1

**Role:** conditional supporting reference for evidence/research methodologies.

Retained only when the authored artifact makes research, experimental, formal, numerical, or empirical claims.

## Synthesis decision

The reference corpora show that **Guideline** and **Methodology** are meaningfully different artifact classes. A single monolithic authoring prompt would blur that distinction and conflict with the Prompt Template Standard's routing rules.

The package therefore uses:

```text
router
  -> Guideline Authoring template
  OR
  -> Methodology Authoring template
```

The two templates share category boundaries and source-fidelity requirements but own different internal authoring methods.

## Supplied archive hashes

`Agentic.zip`

`73d9accd71046b04affc65048028071c15955408f7b6392f157137d9a9ef4c5c`

`Guidelines.zip`

`b51d7636488205f37cc14757acd0e396f368a2c874ab011021a68d881a0b8aed`

`Methodologies(1).zip`

`536adc99ce652dbb121330047af1081d5cb947e9065484dc3b59b43b7044a3cf`
