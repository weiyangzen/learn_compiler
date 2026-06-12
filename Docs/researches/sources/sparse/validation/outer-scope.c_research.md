# Research: sources/sparse/validation/outer-scope.c

## Purpose
`sources/sparse/validation/outer-scope.c` is a Sparse validation fixture for scope resolution across nested declarations. The harness names the scenario `There is no scope boundary between global and file scope`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `FOO`.
- Types/data structures: `struct st`.
- Functions or callable symbols: `test`.

## Control Flow
The exercised flow includes conditional branches (`if`: 0); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
uses command-line preprocessing options in `sparse -include $file $file`.

## Integration Points
The validation harness invokes `sparse -include $file $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: There is no scope boundary between global and file scope
- `check-command`: sparse -include $file $file
- Additional harness directives: `check-description`.
