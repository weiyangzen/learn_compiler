# Research: sources/sparse/validation/include-eval.c

## Purpose
`sources/sparse/validation/include-eval.c` is a Sparse validation fixture for preprocessor include evaluation behavior. The harness names the scenario `include-eval.c`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
uses command-line preprocessing options in `sparse -include ./include-eval.inc $file`.

## Integration Points
The validation harness invokes `sparse -include ./include-eval.inc $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: include-eval.c
- `check-command`: sparse -include ./include-eval.inc $file
