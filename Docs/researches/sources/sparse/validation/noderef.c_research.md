# Research: sources/sparse/validation/noderef.c

## Purpose
`sources/sparse/validation/noderef.c` is a Sparse validation fixture for noderef address-space diagnostics. The harness names the scenario `noderef attribute`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__A`.
- Types/data structures: `struct x`, `struct y`.
- Functions or callable symbols: `h`.
- Objects/globals touched by the test: `a`, `b`.
- Attributes under test: `noderef`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: noderef attribute
- Expected diagnostics block has 3 non-empty line(s); representative text: `noderef.c:24:12: warning: incorrect type in assignment (different modifiers)`.
