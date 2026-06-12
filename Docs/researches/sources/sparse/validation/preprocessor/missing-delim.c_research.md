# Research: sources/sparse/validation/preprocessor/missing-delim.c

## Purpose
`sources/sparse/validation/preprocessor/missing-delim.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `missing-delim`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `c`, `s`, `t`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -E $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: missing-delim
- `check-command`: sparse -E $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `preprocessor/missing-delim.c:2:0: warning: missing terminating ' character`.
