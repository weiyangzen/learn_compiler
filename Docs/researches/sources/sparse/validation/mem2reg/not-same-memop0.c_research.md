# Research: sources/sparse/validation/mem2reg/not-same-memop0.c

## Purpose
`sources/sparse/validation/mem2reg/not-same-memop0.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `not-same-memop0`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `local`, `foo`.

## Control Flow
The exercised flow includes loops (`for`: 0, `while`: 1, `do`: 0); labels/gotos (labels: 1, `goto`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -fdump-ir=mem2reg $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: not-same-memop0
- `check-command`: test-linearize -Wno-decl -fdump-ir=mem2reg $file
- Expected output/IR block has 20 non-empty line(s); representative text: `local:`.
