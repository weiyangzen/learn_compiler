# Research: sources/sparse/validation/implicit-KR-arg-type1.c

## Purpose
`sources/sparse/validation/implicit-KR-arg-type1.c` is a Sparse validation fixture for implicit int, return type, and K&R compatibility diagnostics. The harness names the scenario `implicit-KR-arg-type1`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `bar`.
- Objects/globals touched by the test: `a`.

## Control Flow
The exercised flow includes conditional branches (`if`: 2); loops (`for`: 2, `while`: 0, `do`: 0); explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wold-style-definition -Wimplicit-int $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: implicit-KR-arg-type1
- `check-command`: sparse -Wold-style-definition -Wimplicit-int $file
- Expected diagnostics block has 3 non-empty line(s); representative text: `implicit-KR-arg-type1.c:2:9: warning: non-ANSI definition of function 'foo'`.
