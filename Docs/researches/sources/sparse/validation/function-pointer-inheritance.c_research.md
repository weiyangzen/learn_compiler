# Research: sources/sparse/validation/function-pointer-inheritance.c

## Purpose
`sources/sparse/validation/function-pointer-inheritance.c` is a Sparse validation fixture for function pointer type compatibility and attribute inheritance. The harness names the scenario `Function pointer inheritance`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: Function pointer inheritance
