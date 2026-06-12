# Research: sources/sparse/validation/memops/kill-dead-loads00.c

## Purpose
`sources/sparse/validation/memops/kill-dead-loads00.c` is a Sparse validation fixture for memory operation optimization and alias-sensitive cleanup. The harness names the scenario `kill-dead-loads00`. It primarily validates memory-operation cleanup: redundant stores/loads may be killed only when aliasing and volatility permit it.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `foo`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); loops (`for`: 1, `while`: 0, `do`: 0); labels/gotos (labels: 1, `goto`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is alias-sensitive load/store cleanup in the linear optimizer.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill-dead-loads00
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
