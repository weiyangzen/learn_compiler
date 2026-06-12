# Research: sources/sparse/validation/overflow.c

## Purpose
`sources/sparse/validation/overflow.c` is a Sparse validation fixture for overflow diagnostics for constants and arithmetic. The harness names the scenario `overflow`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `a`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: overflow
- `check-command`: sparse -Wno-decl $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `bug-overflow.c:3:21: warning: integer overflow in expression`.
