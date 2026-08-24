# Guideline / Methodology Authoring Template Family v1.0.0

Reusable prompt-template family for turning a source-backed operating idea, observed failure pattern, design philosophy, reasoning discipline, or repeatable practice into the correct reusable artifact class:

- **Guideline** — cross-cutting guidance that informs work without defining a complete operating method.
- **Methodology** — a selectable way of thinking or operating with a real procedure, sequence, decision logic, or transformation pattern.

The family deliberately does **not** collapse standards, AGENTS instructions, skills, guidelines, and methodologies into one artifact type.

## Files

- `GUIDELINE_OR_METHODOLOGY_ROUTER_v1.0_20260824.md` — selects the correct artifact class before authoring.
- `GUIDELINE_AUTHORING_PROMPT_TEMPLATE_v1.0_20260824.md` — creates reusable guideline artifacts.
- `METHODOLOGY_AUTHORING_PROMPT_TEMPLATE_v1.0_20260824.md` — creates selectable methodology artifacts.
- `metadata/*.json` — Prompt Template Standard v1.1 metadata contracts.
- `examples/CLASSIFICATION_CASES.md` — positive and negative routing controls.
- `examples/BREADTH_FIRST_STABILIZATION_CASE.md` — worked classification based on the observed hunt-and-peck engineering failure mode.
- `SOURCE_MAP.md` — source roles, lineage, and synthesis decisions.
- `CONFORMANCE_REPORT.md` — package-level validation against the supplied Prompt Template Standard.
- `CHANGELOG.md` — revision history.
- `MANIFEST.json` and `SHA256SUMS` — final package integrity.

## Recommended use

If the desired artifact class is already known, use the specialized template directly.

If the user says something like “turn this into a reusable guideline or methodology” and the correct class is not yet clear, run the router first and then use the selected specialized template.

## Status

**CANDIDATE.** The semantic contract is explicit and tested against representative classification cases, but the supplied Prompt Template Standard requires observed use before canonical promotion.
