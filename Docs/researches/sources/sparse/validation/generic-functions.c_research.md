# Research: sources/sparse/validation/generic-functions.c

## Purpose
`sources/sparse/validation/generic-functions.c` is a Sparse validation fixture for C11 _Generic selection semantics. The harness names the scenario `generic-functions`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `fung`, `TEST`.
- Functions or callable symbols: `funf`, `fund`, `funl`.
- C11 generic selections: 1.

## Control Flow
The exercised flow includes labels/gotos (labels: 2, `goto`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- Generic association matching depends on exact lvalue conversion and qualifier handling.

## Test/Build Signals
- `check-name`: generic-functions
- `check-command`: test-linearize $file
- Expected output/IR block has 15 non-empty line(s); representative text: `testf:`.
