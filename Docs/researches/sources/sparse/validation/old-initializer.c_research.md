# Research: sources/sparse/validation/old-initializer.c

## Purpose
`sources/sparse/validation/old-initializer.c` is a Sparse validation fixture for initializer parsing and object layout. The harness names the scenario `Old initializer`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Objects/globals touched by the test: `i`, `the_s`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: Old initializer
- Expected diagnostics block has 1 non-empty line(s); representative text: `old-initializer.c:5:27: warning: obsolete struct initializer, use C99 syntax`.
