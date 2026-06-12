# Research: sources/sparse/validation/kill-unreachable-phi.c

## Purpose
`sources/sparse/validation/kill-unreachable-phi.c` is a Sparse validation fixture for linear IR instruction removal and dead-code cleanup. The harness names the scenario `kill-unreachable-phi`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `test_menu_iteminfo`, `strcpy`.
- Objects/globals touched by the test: `ansi`, `initA`, `stringA`.

## Control Flow
The exercised flow includes conditional branches (`if`: 2); loops (`for`: 0, `while`: 1, `do`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill-unreachable-phi
- Additional harness directives: `check-description`.
