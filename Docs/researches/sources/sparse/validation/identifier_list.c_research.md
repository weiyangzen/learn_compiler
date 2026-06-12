# Research: sources/sparse/validation/identifier_list.c

## Purpose
`sources/sparse/validation/identifier_list.c` is a Sparse validation fixture for identifier-list and old-style function declarator handling. The harness names the scenario `identifier-list parsing`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `T`.
- Functions or callable symbols: `f`, `g`, `h`, `i_OK`, `j`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: identifier-list parsing
- Expected diagnostics block has 7 non-empty line(s); representative text: `identifier_list.c:2:8: warning: variadic functions must have one named argument`.
