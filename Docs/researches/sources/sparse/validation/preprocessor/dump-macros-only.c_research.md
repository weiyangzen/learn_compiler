# Research: sources/sparse/validation/preprocessor/dump-macros-only.c

## Purpose
`sources/sparse/validation/preprocessor/dump-macros-only.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `dump-macros only -dM`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Macros: `ABC`, `DEF`, `NYDEF`, `STRING`, `CONCAT`, `unlocks`, `apply`.
- Functions or callable symbols: `main`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
uses command-line preprocessing options in `sparse -E -dM -DIJK=ijk -UNDEF -UNYDEF $file`.

## Integration Points
The validation harness invokes `sparse -E -dM -DIJK=ijk -UNDEF -UNYDEF $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: dump-macros only -dM
- `check-command`: sparse -E -dM -DIJK=ijk -UNDEF -UNYDEF $file
- Additional harness directives: `check-output-contains`, `check-output-excludes`.
