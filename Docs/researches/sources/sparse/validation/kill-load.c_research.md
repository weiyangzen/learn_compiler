# Research: sources/sparse/validation/kill-load.c

## Purpose
`sources/sparse/validation/kill-load.c` is a Sparse validation fixture for linear IR instruction removal and dead-code cleanup. The harness names the scenario `kill-load`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `keep`, `kill`, `ind`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: kill-load
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-description`.
