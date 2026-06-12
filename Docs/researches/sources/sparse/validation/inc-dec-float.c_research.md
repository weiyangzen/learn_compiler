# Research: sources/sparse/validation/inc-dec-float.c

## Purpose
`sources/sparse/validation/inc-dec-float.c` is a Sparse validation fixture for increment/decrement operator typing. The harness names the scenario `float inc & dec`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `fincpre`, `fdecpre`, `fincpost`, `fdecpost`.

## Control Flow
The exercised flow includes explicit returns (4). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: float inc & dec
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
