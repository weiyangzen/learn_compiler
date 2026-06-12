# Research: sources/sparse/validation/implicit-KR-arg-type0.c

## Purpose
`sources/sparse/validation/implicit-KR-arg-type0.c` is a Sparse validation fixture for implicit int, return type, and K&R compatibility diagnostics. The harness names the scenario `implicit-KR-arg-type`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Objects/globals touched by the test: `a`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl -Wold-style-definition -Wno-implicit-int $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: implicit-KR-arg-type
- `check-command`: sparse -Wno-decl -Wold-style-definition -Wno-implicit-int $file
- Expected diagnostics block has 1 non-empty line(s); representative text: `implicit-KR-arg-type0.c:2:9: warning: non-ANSI definition of function 'foo'`.
