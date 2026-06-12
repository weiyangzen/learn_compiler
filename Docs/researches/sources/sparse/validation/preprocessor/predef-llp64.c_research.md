# Research: sources/sparse/validation/preprocessor/predef-llp64.c

## Purpose
`sources/sparse/validation/preprocessor/predef-llp64.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `predefined macros for LLP64`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The exercised flow includes loops (`for`: 1, `while`: 0, `do`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
includes `"predef.c"`.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -msize-llp64 $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping. Included helper files must remain compatible because the expected output is a property of the combined translation unit.

## Risks
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: predefined macros for LLP64
- `check-command`: test-linearize -Wno-decl -msize-llp64 $file
- Additional harness directives: `check-output-contains`.
