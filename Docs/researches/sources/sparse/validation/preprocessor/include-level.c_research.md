# Research: sources/sparse/validation/preprocessor/include-level.c

## Purpose
`sources/sparse/validation/preprocessor/include-level.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `include-level`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
includes `"include-level.h"`.

## Integration Points
The validation harness invokes `sparse -E $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping. Included helper files must remain compatible because the expected output is a property of the combined translation unit. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: include-level
- `check-command`: sparse -E $file
- Expected output/IR block has 2 non-empty line(s); representative text: `"preprocessor/include-level.c": 0`.
