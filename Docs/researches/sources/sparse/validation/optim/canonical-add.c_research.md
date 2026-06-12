# Research: sources/sparse/validation/optim/canonical-add.c

## Purpose
`sources/sparse/validation/optim/canonical-add.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `canonical-add`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `xpc_add_ypc`, `xmc_add_ypc`, `xpc_add_ymc`, `xmc_add_ymc`, `xpc_sub_ypc`, `xmc_sub_ypc`, `xpc_sub_ymc`, `xmc_sub_ymc`.

## Control Flow
The exercised flow includes loops (`for`: 1, `while`: 0, `do`: 0); explicit returns (8). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: canonical-add
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-description`, `check-output-excludes`.
