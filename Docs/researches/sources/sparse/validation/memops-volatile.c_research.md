# Research: sources/sparse/validation/memops-volatile.c

## Purpose
`sources/sparse/validation/memops-volatile.c` is a Sparse validation fixture for memory operation optimization and alias-sensitive cleanup. The harness names the scenario `memops-volatile`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Volatile accesses must not be optimized away or reordered in ways that invalidate the expected memory-operation sequence.

## Test/Build Signals
- `check-name`: memops-volatile
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-contains`.
