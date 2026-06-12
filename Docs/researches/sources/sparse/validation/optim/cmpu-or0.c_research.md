# Research: sources/sparse/validation/optim/cmpu-or0.c

## Purpose
`sources/sparse/validation/optim/cmpu-or0.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cmpu-or0`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `EQ`, `MASK`.
- Functions or callable symbols: `cmpu_ior_lt_lt`, `cmpu_ior_lt_eq`, `cmpu_ior_le_lt`, `cmpu_ior_ge_lt`, `cmpu_ior_ge_eq`, `cmpu_ior_gt_lt`.

## Control Flow
The exercised flow includes explicit returns (6). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: cmpu-or0
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
