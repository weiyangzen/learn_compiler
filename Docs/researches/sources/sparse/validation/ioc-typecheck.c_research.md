# Research: sources/sparse/validation/ioc-typecheck.c

## Purpose
`sources/sparse/validation/ioc-typecheck.c` is a Sparse validation fixture for integer overflow checker type checking. The harness names the scenario `integer constant & conditional expression`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Objects/globals touched by the test: `__invalid_size_argument_for_IOC`, `iocnrs`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: integer constant & conditional expression
