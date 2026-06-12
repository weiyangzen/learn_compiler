# Research: sources/sparse/validation/preprocessor/expand-redef.c

## Purpose
`sources/sparse/validation/preprocessor/expand-redef.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `expand-redef`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Macros: `f`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -E $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: expand-redef
- `check-command`: sparse -E $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `preprocessor/expand-redef.c:3:1: warning: directive in macro's argument list`.
- Expected output/IR block has 1 non-empty line(s); representative text: `1 2 1 2`.
