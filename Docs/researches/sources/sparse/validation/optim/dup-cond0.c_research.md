# Research: sources/sparse/validation/optim/dup-cond0.c

## Purpose
`sources/sparse/validation/optim/dup-cond0.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `dup-cond0`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `f`.

## Control Flow
The exercised flow includes conditional branches (`if`: 2); explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: dup-cond0
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`.
