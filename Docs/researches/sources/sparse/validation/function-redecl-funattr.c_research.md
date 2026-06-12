# Research: sources/sparse/validation/function-redecl-funattr.c

## Purpose
`sources/sparse/validation/function-redecl-funattr.c` is a Sparse validation fixture for function redeclaration compatibility. The harness names the scenario `function-redecl-funattr`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__pure`, `__noreturn`.
- Functions or callable symbols: `p`, `n`.
- Attributes under test: `noreturn`, `pure`.

## Control Flow
The exercised flow includes loops (`for`: 0, `while`: 1, `do`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: function-redecl-funattr
