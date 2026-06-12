# Research: sources/sparse/validation/optim/shift-shift.c

## Purpose
`sources/sparse/validation/optim/shift-shift.c` is a Sparse validation fixture for shift expression typing and optimization. The harness names the scenario `shift-shift`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `shl0`, `shl1`, `shl2`, `shl3`, `lsr0`, `lsr1`, `lsr2`, `lsr3`, `asr0`, `asr1`, `asr2`, `asr3`.

## Control Flow
The exercised flow includes explicit returns (12). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: shift-shift
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 56 non-empty line(s); representative text: `shl0:`.
