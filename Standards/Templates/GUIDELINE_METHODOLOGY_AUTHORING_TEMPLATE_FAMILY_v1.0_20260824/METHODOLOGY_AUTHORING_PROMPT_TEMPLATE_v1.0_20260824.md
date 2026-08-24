---
template_id: methodology-authoring
version: 1.0.0
status: CANDIDATE
task_class: reusable-method-authoring
purpose: Produce a selectable methodology that turns an operating philosophy, observed success/failure pattern, or source-backed practice into a coherent repeatable method without claiming universal authority.
use_when:
  - a reusable approach depends on a real process, decision procedure, feedback loop, or staged progression
  - an operating philosophy needs to become executable enough to guide repeated work
  - source material contains a method whose invariants and sequence should be reconstructed and made reusable

do_not_use_when:
  - unordered cross-cutting guidance is sufficient
  - the artifact is intended as a mandatory canonical Standard
  - the reusable unit is primarily scripts, schemas, tools, validators, or executable assets
  - the instruction is only for one current task
---

# Methodology Authoring Prompt Template

Create a **reusable Methodology** from the supplied problem, practice, philosophy, or source material.

A methodology is a **selectable way of thinking or operating**. It should expose the method strongly enough that another competent user or agent can apply it, adapt it within declared bounds, recognize when it is failing, and know when not to use it.

Do not turn it into a universal law merely because it works well in its intended domain.

## Inputs

- **Methodology topic / working name:** [NAME]
- **Problem pressure or opportunity:** [WHAT RECURRING SITUATION MOTIVATES IT]
- **Target outcome:** [WHAT THE METHOD IS TRYING TO ACHIEVE]
- **Source material:** [FILES / NOTES / EXAMPLES / CONVERSATION / NONE]
- **Known successful behavior:** [OBSERVATIONS / CASES / PRIOR USE]
- **Known failure behavior:** [FAILURES / ANTI-PATTERNS / COUNTEREXAMPLES]
- **Intended users/agents:** [CONSUMERS]
- **Domain and scope:** [WHERE IT APPLIES]
- **Known exclusions:** [WHERE IT SHOULD NOT BE USED]
- **Hard invariants or constraints:** [WHAT MUST SURVIVE]
- **Existing terminology to preserve:** [TERMS / DEFINITIONS / DISTINCTIONS]
- **Authority status:** [DRAFT | CANDIDATE | SELECTABLE | OTHER]
- **Desired depth:** [COMPACT | MODERATE | COMPREHENSIVE]
- **Output filename, if known:** [NAME.md]

## Source and evidence reconstruction

Before designing the method:

1. Inspect every supplied source that can change the method's meaning.
2. Reconstruct the complete intended object before isolating individual rules.
3. Separate:
   - governing user requirements;
   - explicit source method;
   - examples of use;
   - implementation accidents;
   - historical or superseded choices;
   - your own synthesis.
4. Preserve existing terminology when it encodes a real distinction.
5. Keep source conflicts visible.
6. Use existing Methodology examples to learn how methodologies may be expressed, **not** to force every method into the same blueprint.
7. Do not copy speculative explanations of LLM cognition or other internal mechanisms as fact. Prefer observed behavior, structural rationale, or explicitly labeled hypotheses.

If a local reading conflicts with the larger source structure, assume the reading is incomplete and investigate before authoring around it.

## Classification guard

A Methodology should primarily answer:

> **How should this class of work be approached, progressed, adapted, and checked?**

It should have a real operating structure such as:

- ordered phases;
- a decision procedure;
- a repeated loop;
- a transformation sequence;
- a set of gates with dependency order;
- a feedback/adaptation process.

Do not fabricate phases merely to satisfy the template. If the idea is fundamentally unordered cross-cutting advice, author a **Guideline** instead.

Do not silently promote the methodology into:

- a canonical Standard;
- a project-specific architecture;
- a Skill package;
- a universal workflow for unrelated tasks.

## Method reconstruction

Before writing the workflow, establish the method's load-bearing structure:

1. **Problem pressure** — What recurring failure, friction, or opportunity gives the methodology a reason to exist?
2. **Target state** — What changes when the method succeeds?
3. **Invariants** — What must remain true throughout application?
4. **Observables** — What evidence or state does the practitioner inspect?
5. **Transformations** — What does each step actually change?
6. **Dependencies** — Which steps logically depend on earlier steps?
7. **Feedback** — How does new evidence alter the next action?
8. **Terminal condition** — When is an application of the method complete enough to hand off or stop?
9. **Failure surfaces** — What predictable misuse or local optimization breaks the method?
10. **Escape conditions** — When should a different methodology be selected instead?

The resulting sequence should be **earned by dependencies**, not imposed because numbered phases look professional.

## Drafting architecture

Use the structure that best matches the method. The following is a strong default, not a mandatory table of contents.

### 1. Title and identity

Give the methodology a stable, memorable name only if the concept earns one.

Include version/status/scope when useful.

### 2. Objective / core proposition

State the method's central claim or operating idea precisely.

Explain what it is designed to accomplish and what problem it addresses.

### 3. Use when / do not use when

State observable selection conditions.

A methodology is valuable partly because it can be **not selected** when the task does not fit.

### 4. Core stance and invariants

Define the principles that constrain every phase of the method.

Keep invariants separate from implementation techniques. Techniques may change while the methodology remains recognizable.

### 5. Inputs / starting state

Identify what the method consumes or requires:

- observations;
- source material;
- state;
- constraints;
- evidence;
- user goals;
- existing artifacts.

Distinguish required from optional inputs when material.

### 6. Operating method

Describe the actual sequence, loop, gates, or decision process.

For each phase or step, state as relevant:

- **purpose**;
- **inputs inspected**;
- **action / transformation**;
- **decision rule**;
- **output or state change**;
- **failure condition**;
- **what the next step depends on**.

Do not over-decompose atomic work.

### 7. Adaptation and feedback

Explain how the method responds when:

- evidence contradicts the working model;
- a step fails;
- new constraints appear;
- the task is smaller or larger than expected;
- a neighboring methodology becomes more appropriate.

A methodology that cannot react to evidence becomes ritual.

### 8. Verification / success evidence

State how the practitioner knows the method worked.

Use observable consequences appropriate to the domain:

- test results;
- reduced failure recurrence;
- preserved invariants;
- improved reproducibility;
- measured performance;
- reviewer acceptance;
- successful transfer;
- negative controls;
- stable downstream behavior.

Do not claim empirical superiority without empirical evidence.

### 9. Failure modes / anti-patterns

Name predictable ways the method degrades.

For each important anti-pattern, explain **why it violates the method's structure**.

### 10. Examples / worked application

When useful, include one representative case showing how the method changes action.

Prefer a real or source-grounded example over invented pseudo-complexity.

### 11. Practical interpretation

Translate the methodology into a compact operational summary without stripping away its important distinctions.

### 12. Final rule or terminal principle

Optional. Use only when one sentence genuinely captures the method without replacing the full method.

## Special requirement for failure-driven methodologies

When the methodology is created in response to a recurring failure pattern, do not encode only the last observed fix.

Perform a **failure-closure synthesis** first:

1. reconstruct the full failure chain;
2. identify adjacent failure classes implied by the same root cause;
3. distinguish symptom, local cause, systemic cause, and enabling condition;
4. determine what earlier gate would have prevented the entire cluster;
5. make the methodology operate at that earlier structural level;
6. include regression/negative controls for the failure class, not just the latest instance.

The user should not become the iterative integration-test harness for a methodology that was supposed to prevent predictable recurrence.

## Writing requirements

The Methodology must be:

- implementable rather than slogan-driven;
- explicit about selection conditions;
- dependency-aware;
- adaptable to evidence;
- honest about what is observed versus hypothesized;
- resistant to cargo-cult repetition;
- scoped to the task class that gives it meaning;
- free of arbitrary phase inflation;
- free of invented authority;
- free of unnecessary jargon or metaphor.

A methodology may be philosophically distinctive. Its operating consequences must still be concrete.

## Validation pass

Before delivering, attack the draft:

1. **Identity:** Is there truly a method here, or only a list of good ideas?
2. **Selection:** Can a practitioner tell when to use and not use it?
3. **Dependency logic:** Is the sequence justified by the work, or merely numbered?
4. **Invariant preservation:** Does every phase protect the claimed core principles?
5. **Failure closure:** For failure-driven methods, does it prevent the class of failure rather than patch the last symptom?
6. **Adaptation:** Can contradictory evidence change the path?
7. **Negative controls:** What behavior would look similar but violate the method?
8. **Completion:** Is there an observable stopping/handoff condition?
9. **Scope:** Has the method been incorrectly universalized?
10. **Neighbor boundaries:** Has it absorbed Standard, Skill, AGENTS, persona, or project-specific architecture responsibilities?
11. **Source fidelity:** Are source claims preserved at their actual strength?
12. **Mechanism discipline:** Are causal/model-internal explanations supported, or should they be rewritten as operational observations?
13. **Economy:** Can any phase or abstraction be removed without losing a real dependency?

Repair failures before delivery.

## Output contract

Return the finished **Markdown Methodology artifact**.

Do not return only an outline unless the user asks for an outline.

Do not lead with a long meta-explanation. The artifact is the deliverable.

If unresolved source conflicts or missing semantic inputs prevent a faithful method, surface that exact blocker rather than inventing the missing structure.
