# Research: sources/sparse/validation/inline-early/unreplaced-abstract.c

## Purpose
`sources/sparse/validation/inline-early/unreplaced-abstract.c` is a Sparse validation fixture for inline expansion and early inline parsing behavior. The harness names the scenario `unreplaced-abstract`. It primarily validates early inline expansion and parser recovery around inline bodies.

## Important APIs/Data Structures
- Functions or callable symbols: `f0`, `f1`, `_Static_assert`, `g0`, `g1`, `goo`, `moo`, `f`.

## Control Flow
The exercised flow includes explicit returns (4). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: unreplaced-abstract
