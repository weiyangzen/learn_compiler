# Research: sources/sparse/validation/generic-dr481.c

## Purpose
`sources/sparse/validation/generic-dr481.c` is a Sparse validation fixture for C11 _Generic selection semantics. The harness names the scenario `generic-dr481`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- C11 generic selections: 6.

## Control Flow
The exercised flow includes loops (`for`: 3, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Generic association matching depends on exact lvalue conversion and qualifier handling.

## Test/Build Signals
- `check-name`: generic-dr481
- Expected diagnostics block has 3 non-empty line(s); representative text: `generic-dr481.c:2:32: error: no generic selection for 'char *'`.
