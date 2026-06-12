# Research: sources/sparse/validation/foul-scalar.c

## Purpose
`sources/sparse/validation/foul-scalar.c` is a Sparse validation fixture for invalid or suspicious operator/type combinations. The harness names the scenario `foul-scalar`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__bitwise`.
- Types/data structures: `__be16`.
- Functions or callable symbols: `foo`.
- Attributes under test: `bitwise`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: foul-scalar
