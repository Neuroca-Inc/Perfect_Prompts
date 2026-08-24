# Classification Cases

These cases test routing behavior. They are not canonical content examples.

## Case 1 — Cross-cutting truth discipline

**Input:** “Create reusable guidance telling agents to distinguish verified facts from inference, preserve uncertainty, and challenge contradictions with evidence.”

**Expected:** `GUIDELINE`

**Why:** The content governs conduct across many tasks but does not require a complete ordered operating sequence.

## Case 2 — Failure-cluster stabilization

**Input:** “When a build fails, trace the full runtime path and dependency closure, fix related defects together, add regression tests for each failure class, and rerun the end-to-end path before handing the user another command.”

**Expected:** `METHODOLOGY`

**Why:** The idea defines an ordered failure-handling procedure with inspection, closure, repair, regression, and handoff gates.

## Case 3 — File-size requirement

**Input:** “All new functional Python files must remain at or below 500 logical LOC unless an explicitly reviewed exception exists.”

**Expected:** `STANDARD` or scoped ruleset, not Guideline/Methodology.

**Why:** This is a normative compliance requirement, not an advisory principle or operating method.

## Case 4 — Repository-resident agent behavior

**Input:** “Every coding agent working in this repository must read ARCHITECTURE.md and BUILD_TODO.md before editing source.”

**Expected:** `AGENTS` / persistent project instructions.

**Why:** The instruction continuously governs a specific repository scope.

## Case 5 — Executable publication workflow

**Input:** “Package the method with schemas, a validator, build scripts, reference material, and required output directories.”

**Expected:** `SKILL`.

**Why:** The reusable unit is procedural tooling plus contracts, not only a textual methodology.

## Case 6 — Four-step prompt pattern

**Input:** “Use a repeatable four-step prompting pattern: observation, hard constraints, logical bridge, open architectural question.”

**Expected:** `METHODOLOGY`.

**Why:** The method has an ordered blueprint. The fact that it is compact does not make it a Guideline.

## Case 7 — Communication preference

**Input:** “Prefer concise technical prose, state the why briefly, and avoid generic filler.”

**Expected:** `GUIDELINE` unless promoted into a governing style Standard.

**Why:** It is cross-cutting guidance without a process.
