# Research: sources/sparse/validation/optim/fact-select01.c

## Purpose
`sources/sparse/validation/optim/fact-select01.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `fact-select01`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `add_yx_y`, `add_xy_y`, `add_xy_x`, `add_yx_x`, `add_y_yx`, `ior_yx_y`, `ior_xy_y`, `ior_xy_x`, `ior_yx_x`, `ior_y_yx`, `xor_yx_y`, `xor_xy_y`, `xor_xy_x`, `xor_yx_x`, `xor_y_yx`.

## Control Flow
The exercised flow includes explicit returns (15). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: fact-select01
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
