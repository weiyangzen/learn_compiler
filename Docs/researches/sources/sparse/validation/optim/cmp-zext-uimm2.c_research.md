# Research: sources/sparse/validation/optim/cmp-zext-uimm2.c

## Purpose
`sources/sparse/validation/optim/cmp-zext-uimm2.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cmp-zext-uimm2`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `zext`.
- Functions or callable symbols: `zext_ltu_q`, `zext_ltu_p`, `zext_ltu_0`, `zext_ltu_m`, `zext_leu_q`, `zext_leu_p`, `zext_leu_0`, `zext_leu_m`, `zext_geu_q`, `zext_geu_p`, `zext_geu_0`, `zext_geu_m`, `zext_gtu_q`, `zext_gtu_p`, `zext_gtu_0`, `zext_gtu_m`.

## Control Flow
The exercised flow includes explicit returns (16). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: cmp-zext-uimm2
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
