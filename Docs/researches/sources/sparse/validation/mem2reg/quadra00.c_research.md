# Research: sources/sparse/validation/mem2reg/quadra00.c

## Purpose
`sources/sparse/validation/mem2reg/quadra00.c` is a Sparse validation fixture for promotion of memory temporaries to SSA registers. The harness names the scenario `quadratic phisrc`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Macros: `TEST`.
- Functions or callable symbols: `foo`, `TEST`.
- Objects/globals touched by the test: `d`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); loops (`for`: 0, `while`: 1, `do`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: quadratic phisrc
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
