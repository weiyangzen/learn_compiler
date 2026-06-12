# Research: sources/sparse/validation/mem2reg/broken-phi03.c

## Purpose
`sources/sparse/validation/mem2reg/broken-phi03.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `broken-phi03`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `x`, `i`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); loops (`for`: 1, `while`: 0, `do`: 0); switch dispatch (`switch`: 1, `case`: 2); labels/gotos (labels: 1, `goto`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: broken-phi03
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-description`, `check-output-contains`.
