# Research: sources/sparse/validation/initializer-entry-defined-twice.c

## Purpose
`sources/sparse/validation/initializer-entry-defined-twice.c` is a Sparse validation fixture for initializer parsing and object layout. The harness names the scenario `Initializer entry defined twice`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct normal`, `struct has_union`, `struct empty`, `struct same_offset`.
- Objects/globals touched by the test: `field1`, `field2`, `struct_error`, `x`, `a`, `b`, `z`, `union_error`, `not_an_error`.

## Control Flow
The exercised flow includes loops (`for`: 1, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.

## Test/Build Signals
- `check-name`: Initializer entry defined twice
- Expected diagnostics block has 4 non-empty line(s); representative text: `initializer-entry-defined-twice.c:10:10: warning: Initializer entry defined twice`.
