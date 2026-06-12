# Research: sources/sparse/validation/generic-bad0.c

## Purpose
`sources/sparse/validation/generic-bad0.c` is a Sparse validation fixture for C11 _Generic selection semantics. The harness names the scenario `generic-bad0`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo`, `_Generic`, `void`.
- C11 generic selections: 7.

## Control Flow
The exercised flow includes loops (`for`: 1, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Generic association matching depends on exact lvalue conversion and qualifier handling.

## Test/Build Signals
- `check-name`: generic-bad0
- Expected diagnostics block has 8 non-empty line(s); representative text: `generic-bad0.c:5:33: warning: multiple default in generic expression`.
