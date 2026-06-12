# Research: sources/sparse/validation/plain-char-compatibility.c

## Purpose
`sources/sparse/validation/plain-char-compatibility.c` is a Sparse validation fixture for plain char signedness compatibility. The harness names the scenario `plain-char-compatibility`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `sfoo`, `__builtin_types_compatible_p`, `ufoo`.
- Builtins: `__builtin_types_compatible_p`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: plain-char-compatibility
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-excludes`.
