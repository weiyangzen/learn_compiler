# Research: sources/sparse/validation/preprocessor/double-escapes.c

## Purpose
`sources/sparse/validation/preprocessor/double-escapes.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `double escapes`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Macros: `A`, `B`.
- Objects/globals touched by the test: `p`, `q`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: double escapes
- `check-command`: sparse $file
