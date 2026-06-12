# Research: sources/sparse/validation/inline-early/bug-bad-token.c

## Purpose
`sources/sparse/validation/inline-early/bug-bad-token.c` is a Sparse validation fixture for inline expansion and early inline parsing behavior. The harness names the scenario `bug-bad-token`. It primarily validates early inline expansion and parser recovery around inline bodies.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `foo`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- The main risk is accidental broadening or narrowing of Sparse acceptance for this small C construct without updating the validation expectation.

## Test/Build Signals
- `check-name`: bug-bad-token
- `check-exit-value`: 0
