# Research: sources/sparse/validation/preprocessor/predef.c

## Purpose
`sources/sparse/validation/preprocessor/predef.c` is a Sparse validation fixture for preprocessor macro, include, and builtin behavior. The harness names the scenario `predefined macros: __SIZEOF_<type>__, ...`. It primarily validates the preprocessor front end before normal semantic analysis, using macro expansion, include state, or command-line preprocessing modes.

## Important APIs/Data Structures
- Macros: `BITS`, `SIGN_BIT`, `SMASK`, `UMASK`, `TEST_BIT`, `TEST_MAX`, `TEST_SMAX`, `TEST_UMAX`, `TEST_SIZEOF`.
- Functions or callable symbols: `test`, `TEST_BIT`, `TEST_SMAX`, `TEST_MAX`, `TEST_UMAX`, `TEST_SIZEOF`.

## Control Flow
The exercised flow includes conditional branches (`if`: 3); explicit returns (4). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is preprocessing output, macro state, command-line define handling, or include bookkeeping.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: predefined macros: __SIZEOF_<type>__, ...
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`.
