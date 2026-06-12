# Research: sources/sparse/validation/memops/type-punning-flt2int.c

## Purpose
`sources/sparse/validation/memops/type-punning-flt2int.c` is a Sparse validation fixture for memory operation optimization and alias-sensitive cleanup. The harness names the scenario `type-punning-float-to-int`. It primarily validates memory-operation cleanup: redundant stores/loads may be killed only when aliasing and volatility permit it.

## Important APIs/Data Structures
- Types/data structures: `union u`.
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `i`, `f`, `u`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is alias-sensitive load/store cleanup in the linear optimizer.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: type-punning-float-to-int
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-contains`.
