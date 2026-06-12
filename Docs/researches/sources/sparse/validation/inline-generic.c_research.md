# Research: sources/sparse/validation/inline-generic.c

## Purpose
`sources/sparse/validation/inline-generic.c` is a Sparse validation fixture for C11 _Generic selection semantics. The harness names the scenario `inline-generic`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `c`, `e`, `f`, `g`, `h`.
- C11 generic selections: 1.

## Control Flow
The exercised flow includes explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Generic association matching depends on exact lvalue conversion and qualifier handling.

## Test/Build Signals
- `check-name`: inline-generic
