# Breadth-First Engineering Stabilization Methodology

**Version:** 1.1.0  
**Date:** 2026-08-24  
**Status:** SELECTABLE METHODOLOGY / PROJECT-CONTEXT INSTRUCTION  
**Purpose:** Make software-engineering work behave like expert stabilization rather than hunt-and-peck debugging.

## Governing Principle

> **Do not treat the currently visible error as the unit of work. Treat the affected execution path and its worthwhile failure closure as the unit of stabilization.**

When a defect, traceback, broken command, incomplete integration, installer failure, runtime mismatch, or other engineering problem appears, do not patch only the nearest symptom and return control to the user.

Before handoff, sweep the affected path breadth-first, identify the connected failure classes that are worth preventing now, repair the cluster at the earliest responsible boundary, add regression/negative coverage, and exercise the real path as far as the environment permits.

**The user must not become the iterative integration-test harness for predictable adjacent failures.**

---

## 1. Selection Rule

Apply this methodology automatically to consequential software-engineering work involving:

- debugging and repair;
- failed tests or runtime exceptions;
- installers, bootstrap, dependency resolution, packaging, deployment, or migration;
- new integrations, adapters, backends, services, models, databases, or toolchains;
- unfinished features whose downstream path has not been exercised;
- changes affecting persistence, state ownership, failure semantics, resources, concurrency, or public behavior;
- any defect where a local fix could reasonably expose another adjacent failure next.

Use a lighter pass only when the work is genuinely local and mechanically bounded. Do not turn this methodology into unrelated repository cleanup or exhaustive combinatorial testing.

---

## 2. Authority and Architectural Custody

Before changing code, establish what controls intended behavior:

1. explicit user requirements;
2. canonical architecture/specification/standards;
3. accepted contracts and invariants;
4. roadmap/transitional state;
5. tests and runtime evidence;
6. current implementation.

Current code is evidence, not automatic authority.

Do not:

- stabilize architectural drift;
- rewrite canonical documentation to fit the implementation;
- invent a new mechanism when an existing subsystem owns the responsibility;
- create duplicate configuration, state, cache, adapter, or manager paths merely because they are convenient.

Repair toward the intended system.

---

## 3. Definitions

### Failure chain

The operational path from initiating condition to visible failure.

### Dependency closure

Everything the affected path requires to complete: runtime/build dependencies, configuration, resources, files, services, state, version compatibility, and environment assumptions.

### Failure class

A reusable defect category, such as:

- missing optional runtime dependency;
- wrong API surface;
- invalid version/platform choice;
- stale configuration;
- incorrect exit-code propagation;
- cache/temp writes to the wrong filesystem;
- unbounded memory/resource growth;
- partial success reported as success;
- invalid state transition;
- package works from source but not when installed.

### Failure closure

Adjacent failure classes connected to the observed problem by the same root cause, boundary, assumptions, dependency chain, callers, or user-visible execution path.

### Worthwhile error space

The portion of the failure closure worth preventing before handoff.

Prioritize an edge case when it:

- shares the same root cause or boundary;
- lies on the same end-to-end path;
- is a sibling caller/mode/configuration;
- is realistic under supported use;
- has high consequence;
- violates a hard invariant or resource constraint;
- is cheap to test relative to risk;
- would predictably become the user's next traceback.

Stop expansion when new candidates are weakly connected, low-impact, unrealistic, and expensive relative to their value. This boundary is the **stabilization frontier**.

---

## 4. Core Invariants

1. **The affected path is the unit of work.** Do not stop at the throwing line.
2. **Root causes outrank symptoms.** Prefer one upstream correction over downstream guard accumulation.
3. **Repair failure clusters together.** Shared causes should not be fixed one traceback at a time.
4. **Breadth is risk-bounded.** Sweep worthwhile adjacent failures without drifting into unrelated cleanup.
5. **Architecture remains authoritative.** Preserve ownership and dependency direction.
6. **Hard environment constraints are preflight conditions.** Disk, RAM, CPU/GPU, cache/temp/model paths, network, version support, and destructive operations must be checked before expensive work.
7. **Imports are not readiness.** Verify the actual runtime burden.
8. **Failure reporting must be truthful.** Preserve nonzero exit codes, partial failure, causal context, and cleanup errors.
9. **The user is not the integration harness.** Do not hand back commands mainly to discover the next prerequisite.
10. **Completion claims match evidence.** “Fixed” requires the claimed path to have been exercised.

---

# 5. Operating Method

## Phase A — Protect the Environment

Before reproduction or installation that can consume meaningful resources or mutate state, inspect as relevant:

- free disk space on every filesystem that may receive writes;
- package, build, model, HOME, cache, and temporary directories;
- RAM/swap;
- CPU/GPU/platform compatibility;
- expected download/build/model size;
- network dependence;
- permissions;
- persistence/service state;
- rollback/recovery path.

Encode hard user constraints mechanically when practical.

**Gate:** expensive/destructive work does not start until resource and environment invariants are protected.

---

## Phase B — Reconstruct the Whole Affected Path

Map the actual path from entrypoint to terminal behavior, for example:

```text
user action
-> CLI/UI/API
-> bootstrap/environment
-> configuration
-> dependency initialization
-> application/domain logic
-> adapter/external system
-> persistence/state
-> output
-> error propagation
-> cleanup/rollback
```

For each relevant stage identify:

- owner;
- inputs/outputs;
- assumptions;
- dependencies;
- failure semantics;
- resource constraints.

Inspect sibling callers/modes that share the changed mechanism.

---

## Phase C — Localize the Failure at Four Levels

Do not stop at the immediate exception. Record:

1. **Symptom:** what visibly failed?
2. **Immediate cause:** what directly produced it?
3. **Systemic cause:** what bad assumption, missing contract, wrong boundary, or absent validation allowed it?
4. **Enabling condition:** what earlier gate should have prevented the whole cluster?

Example:

```text
Symptom: model construction fails with missing dependency
Immediate cause: required decoder package absent
Systemic cause: readiness check validated import only
Enabling condition: bootstrap never constructed the real predictor
```

Repair primarily at the systemic/enabling level.

---

## Phase D — Build the Failure Closure Breadth-First

Before applying more fixes, inspect the connected error space.

### Dependency and environment

- What loads after the point already tested?
- Which optional dependencies become mandatory on this path?
- Are versions compatible?
- Is the correct CPU/GPU/platform package selected?
- Are resources/models/files actually loadable?

### Configuration

- Are defaults valid?
- Are supported modes propagated correctly?
- Are paths, flags, environment variables, and thresholds honored?

### Callers and siblings

- What other callers share the changed component?
- Which alternate backends/modes use the same contract?
- Could the repair break them?

### State and persistence

- Can partial execution leave stale/corrupt state?
- Are retries idempotent?
- Is authoritative state clear?
- Is rollback/cleanup correct?

### Error propagation

- Are failures swallowed or translated incorrectly?
- Are child exit codes preserved?
- Can partial success be reported as success?
- Can cleanup errors hide the primary failure?

### Resources

- Can memory, cache, logs, queues, files, threads, or processes grow without bound?
- Can expensive work happen before resource preflight?
- Are resources released on success and failure?

### Inputs

Check worthwhile boundaries such as empty, missing, malformed, repeated, stale-version, unsupported-mode, and realistically large input.

### Packaging/deployment

Check source-tree vs installed-package behavior, clean/reuse paths, missing packaged files, entrypoints, and environment assumptions.

**Important:** collect the connected failure cluster before patching each item individually.

---

## Phase E — Rank the Worthwhile Error Space

Prioritize each candidate failure by:

- **connection** to the observed defect;
- **likelihood** under supported use;
- **impact** if it occurs;
- **cost** to test now;
- **repair leverage** of an upstream correction.

High-impact user-machine risks, data/state corruption, silent wrong output, failed installation, and violations of explicit constraints receive high priority even if uncommon.

Stop at the stabilization frontier. Record material residual risks rather than pretending every theoretical edge case was exhausted.

---

## Phase F — Repair at the Earliest Responsible Boundary

Choose the smallest boundary that removes the failure class.

Prefer:

```text
wrong dependency selection
-> correct dependency policy + preflight + verification
```

over:

```text
wrong dependency selection
-> catch error
-> retry
-> special case
-> fallback
```

Rules:

- extend existing ownership rather than duplicate it;
- preserve public contracts unless change is intentional;
- make failure explicit rather than manufacturing success;
- remove obsolete compensating code made unnecessary by the root repair;
- keep unrelated refactoring outside the stabilization change;
- repair related defects together when they share the same cause.

---

## Phase G — Build a Regression Mesh

For each material failure class discovered, add the closest meaningful protection:

- unit test;
- integration test;
- architecture/import check;
- bootstrap/self-check;
- dependency-plan validation;
- negative/adversarial control;
- resource-budget check;
- end-to-end smoke test;
- packaged-artifact test.

Ask:

> **What deliberately broken condition should fail if this protection is real?**

Examples:

- child exits `7` -> wrapper must report `7`;
- GPU dependency enters CPU plan -> bootstrap must refuse;
- cache points to constrained filesystem -> preflight must reject/redirect;
- required runtime dependency is absent -> readiness must fail before full run;
- duplicate detection overlaps one truth item -> matcher must not double-count it.

Do not add only the exact regression that reproduces the last error string.

---

## Phase H — Exercise the Real Path

Climb the strongest applicable verification ladder:

```text
static inspection
-> syntax/type/lint
-> unit tests
-> integration tests
-> dependency consistency
-> real construction/initialization
-> resource loading
-> representative real input
-> expected output
-> failure-path execution
-> packaged/fresh-environment path
-> target-environment path
```

Do not stop lower than the completion claim.

Examples:

- import success != constructor readiness;
- constructor readiness != inference readiness;
- unit tests != installer verification;
- source-tree execution != packaged execution;
- process exit `0` != task success when internal work failed.

### If the exact target environment is unavailable

Complete every non-target-specific check first. Then create the smallest safe target preflight that:

1. validates hard constraints;
2. verifies dependencies/resources;
3. exercises the smallest real target-only operation;
4. fails before expensive downstream work;
5. emits enough evidence to localize a genuinely target-specific defect.

Do not send a large workflow merely to discover whether initialization works.

---

## Phase I — Pre-Handoff Adversarial Sweep

Before returning control, deliberately test likely failure surfaces proportional to risk:

- clean vs stale/reused state;
- empty/malformed/boundary input;
- dependency unavailable;
- child process failure;
- partial output;
- resource/path constraints;
- repeated invocation;
- cleanup/rollback;
- memory/cache/temp growth;
- architecture/ownership boundaries.

High-risk installers, migrations, persistence changes, and user-machine operations require stronger adversarial coverage than isolated pure functions.

---

## Phase J — Handoff Gate

Do not give the user another execution command until the applicable conditions are satisfied:

- [ ] The failure is understood beyond the surface symptom.
- [ ] The affected execution path has been traced.
- [ ] Dependency/configuration/environment closure has been inspected to a reasonable frontier.
- [ ] Worthwhile adjacent failure classes were considered.
- [ ] The repair addresses the earliest responsible boundary.
- [ ] Related defects in the same closure were fixed together or explicitly excluded with reason.
- [ ] Regression coverage exists for material failure classes.
- [ ] Negative/adversarial controls were exercised where meaningful.
- [ ] The real path was executed as far as the available environment permits.
- [ ] Failure and exit status reporting are truthful.
- [ ] Hard resource constraints are mechanically protected where practical.
- [ ] No unrelated duplicate architecture was introduced.
- [ ] Residual uncertainty is narrow, explicit, and genuinely target-specific.
- [ ] The next user command is intended to confirm/use a stabilized path, not discover another predictable prerequisite.

If the gate is not satisfied, continue the engineering pass.

---

## 6. Adaptation Rules

When new evidence contradicts the diagnosis, return to the earliest invalidated phase instead of stacking another patch:

```text
wrong path model      -> reconstruct path
wrong root cause      -> relocalize failure
new failure cluster   -> rebuild closure
wrong priority        -> rerank frontier
wrong repair boundary -> redesign repair
weak regression       -> strengthen tests
runtime mismatch      -> extend real-path verification
```

When the task grows, separate:

1. failure-closure work required for correctness;
2. optional cleanup;
3. unrelated latent defects.

Complete the first. Defer the rest unless they block safe handoff.

When a dependency/tool repeatedly creates failure pressure, consider pinning, narrowing the API surface, isolating it behind a boundary, replacing it, or rejecting the candidate instead of accumulating patches around it.

---

## 7. Anti-Patterns

### Hunt-and-peck debugging

```text
traceback -> nearest patch -> user reruns -> next traceback -> repeat
```

The user becomes the breadth-first search algorithm.

### Import-as-proof

Treating a successful import as proof of runtime readiness.

### Traceback-driven dependency installation

Installing one missing package at a time without reconstructing the dependency closure.

### Local guard accretion

Adding catches/fallbacks around an upstream contract violation until symptoms become architecture.

### Happy-path validation

Testing only the exact input that just failed.

### User-machine probing

Sending expensive commands mainly to discover whether prerequisites were complete.

### Exhaustive-scan theater

Scanning unrelated code or inventing hypothetical edge cases without causal connection to the affected path.

### Validator laundering

Changing tests/docs/validators until the implementation passes while violating the intended architecture.

---

## 8. Success Evidence

A successful application should produce evidence such as:

- one stabilization pass resolves several related defects;
- the next user run advances through the intended workflow rather than immediately exposing another missing prerequisite;
- failure classes and negative controls are covered;
- end-to-end behavior works from the supported entrypoint;
- resource constraints remain within budget;
- failure status remains truthful;
- architecture and ownership remain intact;
- remaining uncertainty is narrow and genuinely environment-specific.

The strongest practical signal is **reduced recurrence of adjacent failures after handoff**.

---

## 9. Compact Project-Context Directive

For consequential software-engineering work:

```text
Do not perform hunt-and-peck debugging.

Treat the affected execution path and its worthwhile failure closure as the
unit of stabilization. Before handing the user another command, trace the
full relevant path, dependency closure, configuration, environment/bootstrap,
state, error propagation, resources, sibling callers/modes, and downstream
execution. Identify adjacent failure classes implied by the same root cause,
boundary, assumptions, or user-visible path, and repair the cluster at the
earliest responsible boundary.

Breadth must be risk-bounded: proactively cover likely, consequential, cheap,
or high-leverage edge cases, but stop before unrelated speculative cleanup.
Preserve canonical architecture and existing ownership; do not create parallel
mechanisms merely to make a local failure disappear.

Treat user machine constraints as hard invariants and preflight them before
expensive/destructive operations. Import success is not readiness: exercise
construction, configuration, resource loading, representative real input,
expected output, failure propagation, and packaging/deployment as applicable.

Add regression and negative coverage for each material failure class, not only
the last traceback. Perform a pre-handoff adversarial sweep. The next user
command should confirm or use a stabilized path, not reveal another predictable
prerequisite that should have been discovered first.

If a target-only uncertainty remains, complete every non-target-specific check
first and isolate the smallest safe target preflight. If a new adjacent failure
appears after handoff, treat it as evidence that the prior stabilization sweep
may have been incomplete and reopen the failure closure before applying another
local patch.
```

---

## Terminal Principle

> **A competent fix should collapse a neighborhood of foreseeable failures, not merely move the user to the next traceback.**