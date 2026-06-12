# Research: sources/sparse/validation/optim/phi-count00.c

## Purpose
`sources/sparse/validation/optim/phi-count00.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `phi-count00`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `inl`, `foo`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); loops (`for`: 0, `while`: 1, `do`: 0); switch dispatch (`switch`: 1, `case`: 2); labels/gotos (labels: 1, `goto`: 0); explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: phi-count00
- `check-command`: test-linearize -Wno-decl $file
