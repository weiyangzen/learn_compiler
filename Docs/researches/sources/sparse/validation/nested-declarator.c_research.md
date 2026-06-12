# Research: sources/sparse/validation/nested-declarator.c

## Purpose
`sources/sparse/validation/nested-declarator.c` is a Sparse validation fixture for nested declarator and nested function parsing. The harness names the scenario `nested declarator vs. parameters`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `T`.
- Functions or callable symbols: `f`, `g`, `int`, `h`, `i`, `j`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: nested declarator vs. parameters
- Expected diagnostics block has 9 non-empty line(s); representative text: `nested-declarator.c:11:23: warning: missing identifier in declaration`.
