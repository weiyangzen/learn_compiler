# Research: sources/sparse/validation/implicit-ret-type.c

## Purpose
`sources/sparse/validation/implicit-ret-type.c` is a Sparse validation fixture for implicit int, return type, and K&R compatibility diagnostics. The harness names the scenario `implicit-ret-type.c`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `foo`, `bar`.

## Control Flow
The exercised flow includes explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: implicit-ret-type.c
- `check-command`: sparse -Wno-decl $file
- Expected diagnostics block has 3 non-empty line(s); representative text: `implicit-ret-type.c:1:1: warning: 'fun()' has implicit return type`.
