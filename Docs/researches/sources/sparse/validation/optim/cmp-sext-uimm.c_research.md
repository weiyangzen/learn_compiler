# Research: sources/sparse/validation/optim/cmp-sext-uimm.c

## Purpose
`sources/sparse/validation/optim/cmp-sext-uimm.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cmp-sext-uimm`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `sext`, `POS`, `NEG`.
- Functions or callable symbols: `sext_ltu_p2`, `sext_ltu_p1`, `sext_ltu_p0`, `sext_leu_p1`, `sext_leu_p0`, `sext_geu_m1`, `sext_geu_m2`, `sext_gtu_m1`, `sext_gtu_m2`, `sext_gtu_m3`.

## Control Flow
The exercised flow includes explicit returns (10). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: cmp-sext-uimm
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
