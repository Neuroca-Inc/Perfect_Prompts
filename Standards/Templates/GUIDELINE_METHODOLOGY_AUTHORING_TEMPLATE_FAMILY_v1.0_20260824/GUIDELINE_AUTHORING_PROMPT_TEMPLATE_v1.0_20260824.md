---
template_id: guideline-authoring
version: 1.0.0
status: CANDIDATE
task_class: reusable-guidance-authoring
purpose: Produce a durable cross-cutting Guideline from source material, observed practice, or an explicitly stated operating principle without inflating it into a Standard or Methodology.
use_when:
  - reusable cross-cutting guidance should inform reasoning, prompting, review, communication, or execution
  - the guidance contains principles or heuristics but does not require a complete operating workflow
  - a source corpus should be synthesized into a concise reusable guidance artifact

do_not_use_when:
  - the artifact defines a required staged operating procedure or feedback loop
  - the artifact is intended to be canonical compliance authority
  - the reusable unit requires scripts, schemas, validators, tools, or executable packaging
  - the instruction is project-specific persistent AGENTS behavior
---

# Guideline Authoring Prompt Template

Create a **reusable Guideline** from the supplied topic and source material.

The result should be useful as a cross-cutting instruction layer that can inform prompting, reasoning, review, interaction, or execution **without pretending to be a full methodology, canonical standard, skill, or project-specific AGENTS file**.

## Inputs

- **Guideline topic:** [TOPIC / NAME]
- **Observed problem or motivation:** [WHY THIS GUIDANCE IS NEEDED]
- **Desired effect:** [WHAT BETTER BEHAVIOR SHOULD RESULT]
- **Source material:** [FILES / NOTES / EXAMPLES / CONVERSATION / NONE]
- **Intended consumers:** [WHO OR WHAT WILL USE IT]
- **Scope:** [WHERE IT APPLIES]
- **Known exclusions:** [WHERE IT SHOULD NOT APPLY]
- **Existing terminology to preserve:** [TERMS / DEFINITIONS / DISTINCTIONS]
- **Authority status:** [DRAFT | CANDIDATE | ADVISORY | OTHER]
- **Desired depth:** [COMPACT | MODERATE | COMPREHENSIVE]
- **Output filename, if known:** [NAME.md]

## Source-grounding pass

Before drafting:

1. Read all supplied sources that can materially change the artifact.
2. Identify which statements are:
   - explicit user requirements;
   - established source guidance;
   - examples or historical practice;
   - inference or synthesis.
3. Preserve source terminology when it carries meaning.
4. Identify conflicts or inconsistent rules instead of silently merging them.
5. Use neighboring Guideline examples to infer useful **shape and level of detail**, not as a content authority for unrelated topics.
6. Do not reproduce questionable or unsupported claims merely because they appear in an example.

If no sources are supplied, build only from the user's stated intent and clearly bounded general reasoning. Do not invent a historical lineage.

## Classification guard

A Guideline should primarily answer:

> **What principles, heuristics, constraints, or habits should inform this class of work?**

It should **not** become:

- a complete ordered workflow merely to look systematic;
- a compliance standard with false canonical authority;
- a skill package;
- a project-specific architecture document;
- a persona unless persona behavior is genuinely the requested object;
- a dumping ground for every adjacent rule.

If the material actually requires a repeatable process, phase sequence, decision procedure, or feedback loop, stop and classify it as a **Methodology** instead.

## Whole-idea reconstruction

Before writing individual rules, reconstruct the complete intended guidance:

- What recurring problem is this guidance responding to?
- What invariant or principle is the guidance trying to preserve?
- What failure modes does it prevent?
- Which behaviors are means versus ends?
- Which statements are domain-specific and which are truly cross-cutting?
- What would over-applying the guidance break?

Do not extract one memorable sentence and let it redefine the whole idea.

## Drafting architecture

Use only the sections that genuinely fit. Do not add empty ceremonial sections.

### 1. Title and identity

Use a concise human-readable title.

If useful, include:

- version;
- date;
- status;
- scope.

### 2. Core mission / governing idea

State the central purpose in one compact paragraph or principle.

Prefer a load-bearing statement that explains **what the guidance protects or improves**, not marketing language.

### 3. Applicability

State:

- where the guideline helps;
- where it should not be treated as controlling;
- any domain or evidence conditions that matter.

### 4. Core guidance

Organize the actual guidance by semantic topic, not arbitrary numbering.

Each important rule should be:

- specific enough to change behavior;
- general enough to remain reusable;
- traceable to the core purpose;
- phrased at the right strength (`must`, `should`, `prefer`, `avoid`) rather than making everything absolute.

### 5. Decision heuristics

When useful, include compact rules of thumb for ambiguous cases.

Examples of useful forms:

- “If X would change the semantic result, inspect rather than assume.”
- “Prefer A over B when condition C holds.”
- “Treat D as evidence, not authority.”

### 6. Failure modes / anti-patterns

Name the ways the guideline is commonly misunderstood, over-applied, or defeated.

Describe the failure structurally rather than merely saying “do not do this.”

### 7. Examples or contrasts

Use examples only when they sharpen behavior.

Prefer pairs such as:

```text
Good: <behavior that preserves the principle>
Bad:  <nearby behavior that violates it>
```

Do not invent pseudo-evidence, fake code, or irrelevant scenarios.

### 8. Boundaries and nonclaims

Include this section only when the guidance could otherwise be mistaken for a stronger claim.

Examples:

- guidance is not proof;
- a heuristic does not override project canon;
- a communication preference is not evidence;
- a cross-cutting principle is not a mandatory workflow.

### 9. Compact operating summary

End with a short usable summary when the artifact is long enough to need one.

Do not repeat the entire document.

## Writing requirements

The Guideline must be:

- direct and operational;
- semantically coherent;
- specific enough to affect behavior;
- free of generic motivational filler;
- free of invented authority;
- free of unsupported model-mechanism claims;
- internally non-contradictory;
- scoped so it does not become a universal hammer.

Preserve useful boldness. Do not weaken a strong source-backed rule merely to sound cautious.

## Validation pass

Before delivering, test the draft against all of the following:

1. **Identity:** Is this actually guidance rather than a disguised methodology, standard, skill, or AGENTS file?
2. **Scope:** Can a reader tell when it applies and when it does not?
3. **Whole-idea fidelity:** Does the artifact preserve the full intended principle rather than one local slogan?
4. **Actionability:** Can the guidance change a real decision or behavior?
5. **Non-duplication:** Did the draft avoid importing unrelated neighboring standards or methodologies?
6. **Strength calibration:** Are mandatory and advisory statements distinguished correctly?
7. **Source fidelity:** Are source-derived claims faithful, and are unsupported additions excluded or clearly identified?
8. **Anti-pattern coverage:** Are the most likely misuse cases visible?
9. **Internal consistency:** Do any rules contradict one another under the same conditions?
10. **Economy:** Can any section be removed without losing a load-bearing distinction?

Repair failures before delivery.

## Output contract

Return the finished **Markdown Guideline artifact**.

Do not precede it with a long explanation of your process.

When source conflicts, classification concerns, or unresolved claims materially affect the artifact, add a short **Authoring Notes** section *after* the artifact or report the blocker instead of silently laundering the problem into the document.
