# Research: sources/sparse/validation/kill-replaced-insn.c

## Purpose
`sources/sparse/validation/kill-replaced-insn.c` is a Sparse validation fixture for linear IR instruction removal and dead-code cleanup. The harness names the scenario `kill-replaced-insn`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `kill_add`, `kill_scast`, `kill_ucast`, `kill_pcast`, `kill_fcast`, `kill_select`, `kill_setval`, `kill_load`, `kill_store`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); labels/gotos (labels: 1, `goto`: 0); explicit returns (9). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill-replaced-insn
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-excludes`.
