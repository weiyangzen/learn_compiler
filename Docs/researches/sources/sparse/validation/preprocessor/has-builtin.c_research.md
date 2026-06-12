# Research: sources/sparse/validation/preprocessor/has-builtin.c

## Purpose
`sources/sparse/validation/preprocessor/has-builtin.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `has-builtin`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Macros: `__has_builtin`.
- Builtins: `__builtin_abs`, `__builtin_constant_p`, `__builtin_ms_va_list`, `__builtin_offsetof`, `__builtin_types_compatible_p`, `__builtin_va_list`.

## Control Flow
The exercised flow includes conditional branches (`if`: 5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -E $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: has-builtin
- `check-command`: sparse -E $file
- Expected output/IR block has 4 non-empty line(s); representative text: `"has __has_builtin(), yeah!"`.
