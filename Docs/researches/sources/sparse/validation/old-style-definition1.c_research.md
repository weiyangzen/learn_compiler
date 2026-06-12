# Research: sources/sparse/validation/old-style-definition1.c

## Purpose
`sources/sparse/validation/old-style-definition1.c` is a Sparse validation fixture for initializer parsing and object layout. The harness names the scenario `old-stype-definition enabled`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `a`, `b`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wold-style-definition $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: old-stype-definition enabled
- `check-command`: sparse -Wold-style-definition $file
- Expected diagnostics block has 1 non-empty line(s); representative text: `old-style-definition1.c:4:9: warning: non-ANSI definition of function 'foo'`.
