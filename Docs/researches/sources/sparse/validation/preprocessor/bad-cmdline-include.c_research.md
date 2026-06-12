# Research: sources/sparse/validation/preprocessor/bad-cmdline-include.c

## Purpose
`sources/sparse/validation/preprocessor/bad-cmdline-include.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `bad-cmdline-include`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
uses command-line preprocessing options in `sparse -include $file`.

## Integration Points
The validation harness invokes `sparse -include $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: bad-cmdline-include
- `check-command`: sparse -include $file
- Expected diagnostics block has 2 non-empty line(s); representative text: `command-line: note: in included file (through builtin):`.
