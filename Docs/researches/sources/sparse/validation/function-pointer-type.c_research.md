# Research: sources/sparse/validation/function-pointer-type.c

## Purpose
`sources/sparse/validation/function-pointer-type.c` is a Sparse validation fixture for function pointer type compatibility and attribute inheritance. The harness names the scenario `type of function pointers`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `fa`, `f0`, `f1`, `f2`, `f3`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: type of function pointers
- `check-command`: sparse -Wno-decl $file
