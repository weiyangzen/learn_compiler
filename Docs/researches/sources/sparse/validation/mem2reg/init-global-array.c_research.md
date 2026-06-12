# Research: sources/sparse/validation/mem2reg/init-global-array.c

## Purpose
`sources/sparse/validation/mem2reg/init-global-array.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `init global array`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `sarray`.
- Objects/globals touched by the test: `a`, `s`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: init global array
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-excludes`.
