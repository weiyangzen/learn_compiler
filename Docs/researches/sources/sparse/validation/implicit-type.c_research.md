# Research: sources/sparse/validation/implicit-type.c

## Purpose
`sources/sparse/validation/implicit-type.c` is a Sparse validation fixture for implicit int, return type, and K&R compatibility diagnostics. The harness names the scenario `implicit-type.c`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Objects/globals touched by the test: `a`, `b`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: implicit-type.c
- `check-command`: sparse -Wno-decl $file
- Expected diagnostics block has 3 non-empty line(s); representative text: `implicit-type.c:1:8: warning: 'a' has implicit type`.
