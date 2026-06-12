# Research: sources/sparse/validation/optim/cmp-zext-simm.c

## Purpose
`sources/sparse/validation/optim/cmp-zext-simm.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `cmp-zext-simm`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `ZEXT`, `BITS`.
- Functions or callable symbols: `zext_ult`, `zext_ule`, `zext_uge`, `zext_ugt`, `zext_0le`, `zext_0ge`, `zext_llt`, `zext_lle`, `zext_lge`, `zext_lgt`.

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
- `check-name`: cmp-zext-simm
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
