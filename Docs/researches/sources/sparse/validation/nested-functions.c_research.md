# Research: sources/sparse/validation/nested-functions.c

## Purpose
`sources/sparse/validation/nested-functions.c` is a Sparse validation fixture for nested declarator and nested function parsing. The harness names the scenario `nested-functions`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `test_ok`, `nested_ok`, `test_ko`, `nested_ko`, `test_inline`, `nested`, `test_inline_ko`.

## Control Flow
The exercised flow includes explicit returns (8). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: nested-functions
- Expected diagnostics block has 1 non-empty line(s); representative text: `nested-functions.c:32:32: warning: unreplaced symbol 'a'`.
