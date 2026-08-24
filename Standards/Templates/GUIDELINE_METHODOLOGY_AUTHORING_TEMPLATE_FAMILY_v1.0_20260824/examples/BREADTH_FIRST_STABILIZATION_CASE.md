# Worked Classification: Breadth-First Stabilization

## Source problem

A coding agent repeatedly performs this loop:

```text
observe one traceback
-> patch nearest cause
-> return control to user
-> discover adjacent failure
-> patch again
-> repeat
```

The desired behavior is to inspect the whole affected runtime path, dependency closure, configuration, environment, error propagation, likely adjacent edge cases, and end-to-end execution path before asking the user to run another command.

## Classification

**METHODOLOGY**

This is more than a Guideline such as “be thorough.” It defines a repeatable operating procedure with ordered burdens:

1. capture the observed failure;
2. trace the full affected path;
3. expand to the related failure closure;
4. repair the cluster at the earliest responsible boundary;
5. add regression coverage for the discovered failure classes;
6. execute the real end-to-end path;
7. hand control back only after the affected path is green or the exact residual target-only boundary is identified.

## Why the classification matters

If authored as a loose Guideline, an agent can satisfy it rhetorically while continuing local patching.

As a Methodology, the artifact can define observable gates and completion conditions. The user no longer needs to act as the integration-test loop for failures that should have been discovered in the stabilization pass.

## Source terms to preserve

- hunt-and-peck debugging / engineering;
- breadth-first stabilization;
- failure chain;
- dependency closure;
- failure class;
- end-to-end execution path;
- user must not become the iterative integration-test harness.

## Negative control

“Fix the traceback, then run the same command again” is **not** an application of the methodology even when the local fix is correct.
