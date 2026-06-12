# Research: sources/sparse/validation/packed-bitfield2.c

## Purpose
`sources/sparse/validation/packed-bitfield2.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `packed-bitfield2`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct bf2`.
- Functions or callable symbols: `_Static_assert`.
- Attributes under test: `packed`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: packed-bitfield2
