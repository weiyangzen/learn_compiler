# Research: sources/sparse/validation/infinite-loop01.c

## Purpose
`sources/sparse/validation/infinite-loop01.c` is a Sparse validation fixture for control-flow graph handling for non-terminating loops. The harness names the scenario `infinite loop 01`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `fnp`, `fnm`, `fna`, `fno`, `fnx`, `fnl`, `fnr`.
- Objects/globals touched by the test: `a`.

## Control Flow
The exercised flow includes loops (`for`: 7, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: infinite loop 01
- `check-command`: sparse -Wno-decl $file
- Additional harness directives: `check-timeout`.
