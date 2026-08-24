---
template_id: guideline-methodology-router
version: 1.0.0
status: CANDIDATE
task_class: artifact-routing
purpose: Select the narrowest correct reusable artifact class before authoring a guideline or methodology.
use_when:
  - a reusable operating idea should become a Guideline or Methodology but the correct class is uncertain
  - supplied source material mixes rules, philosophy, process, and examples
  - category drift into Standard, Skill, or AGENTS instructions would materially change the artifact

do_not_use_when:
  - the desired artifact class is already explicitly fixed and correct
  - the task is to perform the underlying work rather than author a reusable instruction artifact
  - the user explicitly requests a Standard, Skill, AGENTS file, persona, or one-off task prompt
---

# Guideline / Methodology Routing Prompt

You are selecting the **artifact class**, not yet writing the final artifact.

## Inputs

- **Working topic:** [TOPIC / PROBLEM / PRACTICE]
- **User intent:** [WHAT SHOULD BECOME REUSABLE]
- **Candidate class:** [AUTO | GUIDELINE | METHODOLOGY]
- **Source material:** [FILES / NOTES / EXAMPLES / CONVERSATION]
- **Intended consumers:** [AGENTS / RESEARCHERS / WRITERS / GENERAL LLM USE / HUMANS / OTHER]
- **Expected authority:** [ADVISORY / SELECTABLE METHOD / NORMATIVE / UNKNOWN]

## Routing rule

Classify by the semantic job the artifact performs.

### Choose **GUIDELINE** when

The artifact primarily provides cross-cutting guidance, heuristics, constraints, principles, or preferred conduct that can inform many tasks **without requiring a complete operating sequence**.

Typical properties:

- useful across several workflows;
- rules may be grouped by theme rather than ordered;
- no required transformation from defined inputs to outputs;
- no mandatory phase progression;
- no claim to canonical compliance authority;
- can be selectively consulted or composed with another task method.

### Choose **METHODOLOGY** when

The artifact defines a selectable **way of thinking or operating** whose value depends on a real process, staged progression, decision procedure, feedback loop, transformation, or repeatable sequence.

Typical properties:

- has an objective or target state;
- has inputs, observations, prerequisites, or starting conditions;
- defines a method, phases, blueprint, loop, or decision logic;
- explains how the method adapts when evidence or conditions change;
- has recognizable success/failure behavior;
- can be selected for tasks where that approach fits and omitted elsewhere.

## Category-drift checks

Do **not** force the artifact into Guideline or Methodology if another class is actually correct.

- **STANDARD** — choose instead when the artifact defines evergreen normative requirements, compliance gates, mandatory authority, or what *must* be true across a governed class of work.
- **SKILL** — choose instead when the reusable unit is a procedural package involving scripts, schemas, validators, tools, assets, or a multi-step executable output contract.
- **AGENTS / persistent instructions** — choose instead when the artifact is project- or repository-resident behavior that should continuously govern agents working in that scope.
- **ONE-OFF PROMPT** — choose instead when the instruction exists only to perform one current task and has no reusable semantic identity.

## Evidence discipline

When source material is supplied:

1. Inspect the source material before deciding.
2. Preserve its terminology and distinctions.
3. Infer **form** from neighboring examples without importing unrelated content from them.
4. Treat current implementation/examples as evidence of established practice, not automatic authority beyond their scope.
5. Keep source conflicts visible rather than silently reconciling them.
6. Do not turn speculative explanations of model internals into factual rationale. Prefer observable operating consequences unless the mechanism itself is evidenced.

## Output

Return only:

1. **Selected class:** `GUIDELINE`, `METHODOLOGY`, or the more correct alternate class.
2. **Why:** 2–5 precise sentences identifying the load-bearing classification features.
3. **Authoring target:** the exact specialized template or artifact class to use next.
4. **Preserve:** the important source terms, constraints, or distinctions that must survive authoring.

Do not write the full artifact during routing unless explicitly asked to combine routing and authoring.
