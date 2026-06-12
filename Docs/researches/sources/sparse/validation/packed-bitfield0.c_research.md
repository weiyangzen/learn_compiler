# Research: sources/sparse/validation/packed-bitfield0.c

## Purpose
`sources/sparse/validation/packed-bitfield0.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `packed-bitfield0`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `alignof`, `__packed`.
- Types/data structures: `struct sa`.
- Functions or callable symbols: `_Static_assert`, `get_size`, `chk_align`, `fp0`, `fpx`, `fglobal`, `flocal`, `main`, `fun`.
- Objects/globals touched by the test: `g`, `l`, `sa`.
- Attributes under test: `packed`.

## Control Flow
The exercised flow includes explicit returns (6). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: packed-bitfield0
