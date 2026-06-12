# Research: sources/sparse/validation/optim/cse-dual-compare.c

## Purpose
`sources/sparse/validation/optim/cse-dual-compare.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cse-dual-compare`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `eqeq`, `nene`, `ltgt`, `lege`, `gele`, `gtlt`, `eneqne`, `enneeq`, `enltle`, `enlelt`, `engegt`, `engtge`, `neeqne`, `neneeq`, `neltle`, `nelelt`, plus 2 more.

## Control Flow
The exercised flow includes explicit returns (18). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: cse-dual-compare
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-excludes`.
