# Research: sources/sparse/validation/optim/bitfield-init-zero.c

## Purpose
`sources/sparse/validation/optim/bitfield-init-zero.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield implicit init zero`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct bfu`, `struct bfs`.
- Functions or callable symbols: `bfuu_init`, `bfus_init`, `bfu_get0`, `bfsu_init`, `bfss_init`, `bfs_get0`.
- Objects/globals touched by the test: `bf`.

## Control Flow
The exercised flow includes explicit returns (6). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bitfield implicit init zero
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 32 non-empty line(s); representative text: `bfuu_init:`.
