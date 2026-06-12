# Research: sources/sparse/validation/optim/shift-big.c

## Purpose
`sources/sparse/validation/optim/shift-big.c` is a Sparse validation fixture for shift expression typing and optimization. The harness names the scenario `optim/shift-big.c`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `u32`, `s32`.
- Functions or callable symbols: `asr31`, `asr32`, `asr33`, `lsr31`, `lsr32`, `lsr33`, `shl31`, `shl32`, `shl33`.

## Control Flow
The exercised flow includes explicit returns (9). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -m64 $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.

## Test/Build Signals
- `check-name`: optim/shift-big.c
- `check-command`: test-linearize -Wno-decl -m64 $file
- Expected output/IR block has 45 non-empty line(s); representative text: `asr31:`.
