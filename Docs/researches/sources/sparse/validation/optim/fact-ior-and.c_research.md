# Research: sources/sparse/validation/optim/fact-ior-and.c

## Purpose
`sources/sparse/validation/optim/fact-ior-and.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `fact-ior-and`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `fr_abx`, `fl_abx`, `fm_abx`, `fn_abx`, `fr_bax`, `fl_bax`, `fm_bax`, `fn_bax`, `fr_axb`, `fl_axb`, `fm_axb`, `fn_axb`, `fr_bxa`, `fl_bxa`, `fm_bxa`, `fn_bxa`.

## Control Flow
The exercised flow includes explicit returns (16). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: fact-ior-and
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
