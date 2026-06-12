# Research: sources/sparse/validation/optim/cgoto01.c

## Purpose
`sources/sparse/validation/optim/cgoto01.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cgoto01`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `abort`, `foo`.
- Objects/globals touched by the test: `label`.
- Attributes under test: `__noreturn__`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); labels/gotos (labels: 2, `goto`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: cgoto01
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
