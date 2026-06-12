# Research: sources/sparse/validation/old-initializer-nowarn.c

## Purpose
`sources/sparse/validation/old-initializer-nowarn.c` is a Sparse validation fixture for initializer parsing and object layout. The harness names the scenario `Old initializer with -Wno-old-initializer`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Objects/globals touched by the test: `i`, `the_s`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -Wno-old-initializer` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: Old initializer with -Wno-old-initializer
- `check-command`: sparse -Wno-old-initializer
