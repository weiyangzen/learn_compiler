# Research: sources/sparse/validation/kill-insert-branch.c

## Purpose
`sources/sparse/validation/kill-insert-branch.c` is a Sparse validation fixture for linear IR instruction removal and dead-code cleanup. The harness names the scenario `kill insert-branch`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `bar`.
- Objects/globals touched by the test: `b`.

## Control Flow
The exercised flow includes conditional branches (`if`: 3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill insert-branch
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
