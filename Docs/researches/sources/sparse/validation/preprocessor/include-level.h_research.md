# Research: sources/sparse/validation/preprocessor/include-level.h

## Purpose
`sources/sparse/validation/preprocessor/include-level.h` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The exercised flow includes labels/gotos (labels: 1, `goto`: 0). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
is a helper include fragment consumed by neighboring validation cases.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- No inline `check-*` footer is present; coverage is supplied when another listed validation file includes this fragment or when the harness treats the file as raw input.
