# Research: sources/sparse/validation/non-pointer-null.c

## Purpose
`sources/sparse/validation/non-pointer-null.c` is a Sparse validation fixture for null pointer constant compatibility. The harness names the scenario `Using plain integer as NULL pointer`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Objects/globals touched by the test: `p`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: Using plain integer as NULL pointer
- Expected diagnostics block has 1 non-empty line(s); representative text: `non-pointer-null.c:1:18: warning: Using plain integer as NULL pointer`.
