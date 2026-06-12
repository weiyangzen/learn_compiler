# Research: sources/sparse/validation/optim/bitfield-store-load0.c

## Purpose
`sources/sparse/validation/optim/bitfield-store-load0.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `optim store/load bitfields`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct u`, `struct s`.
- Functions or callable symbols: `ufoo`, `sfoo`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: optim store/load bitfields
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 11 non-empty line(s); representative text: `ufoo:`.
