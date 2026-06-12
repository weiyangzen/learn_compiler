# Research: sources/sparse/validation/mem2reg/missing-return.c

## Purpose
`sources/sparse/validation/mem2reg/missing-return.c` is a Sparse validation fixture for missing return diagnostics and CFG termination. The harness names the scenario `missing-return`. It primarily validates the mem2reg pass: addressable temporaries, loads, stores, aliases, and phi sources should be promoted or preserved as directed by the expected IR.

## Important APIs/Data Structures
- Functions or callable symbols: `f1`, `f0`, `fx`, `bar`.

## Control Flow
The exercised flow includes conditional branches (`if`: 4); explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -m32 -fdump-ir=mem2reg -Wno-decl $file` for this file or for the named input set. The reportable integration point is the SSA promotion pipeline and the optimizer passes that consume promoted values.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.

## Test/Build Signals
- `check-name`: missing-return
- `check-command`: test-linearize -m32 -fdump-ir=mem2reg -Wno-decl $file
