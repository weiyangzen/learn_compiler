# Research: sources/sparse/validation/infinite-loop04.c

## Purpose
`sources/sparse/validation/infinite-loop04.c` is a Sparse validation fixture for control-flow graph handling for non-terminating loops. The harness names the scenario `internal infinite loop (4)`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `use`, `foo`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); loops (`for`: 0, `while`: 1, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: internal infinite loop (4)
- `check-command`: sparse $file
- Additional harness directives: `check-timeout`.
