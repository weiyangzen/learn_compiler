# Research: sources/sparse/validation/optim/bool-context-fp.c

## Purpose
`sources/sparse/validation/optim/bool-context-fp.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `bool context fp`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `bool`.
- Functions or callable symbols: `bfimp`, `bfexp`, `bfnot`, `ifnot`, `bfior`, `ifior`, `bfand`, `ifand`.

## Control Flow
The exercised flow includes explicit returns (8). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: bool context fp
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 58 non-empty line(s); representative text: `bfimp:`.
