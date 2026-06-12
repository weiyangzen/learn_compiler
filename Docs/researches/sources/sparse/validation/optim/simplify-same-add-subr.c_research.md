# Research: sources/sparse/validation/optim/simplify-same-add-subr.c

## Purpose
`sources/sparse/validation/optim/simplify-same-add-subr.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `simplify-same-add-subr`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `add_subr`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: simplify-same-add-subr
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 4 non-empty line(s); representative text: `add_subr:`.
