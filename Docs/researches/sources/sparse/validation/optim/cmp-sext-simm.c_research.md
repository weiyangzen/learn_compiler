# Research: sources/sparse/validation/optim/cmp-sext-simm.c

## Purpose
`sources/sparse/validation/optim/cmp-sext-simm.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cmp-sext-simm`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `sext`, `POS`, `NEG`.
- Functions or callable symbols: `lt_ge0`, `lt_ge1`, `lt_ge2`, `lt_gex`, `lt_gey`, `le_ge0`, `le_ge1`, `le_ge2`, `le_gex`, `le_gey`, `ge_ge0`, `ge_ge1`, `ge_ge2`, `ge_gex`, `ge_gey`, `gt_ge0`, plus 24 more.

## Control Flow
The exercised flow includes explicit returns (40). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: cmp-sext-simm
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
