# Research: sources/sparse/validation/linear/shift-assign1.c

## Purpose
`sources/sparse/validation/linear/shift-assign1.c` is a Sparse validation fixture for shift expression typing and optimization. The harness names the scenario `shift-assign1`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `s16`, `s32`, `s64`, `u16`, `u32`, `u64`.
- Functions or callable symbols: `s16s16`, `s16s32`, `s16s64`, `s16u16`, `s16u32`, `s16u64`, `s32s16`, `s32s32`, `s32s64`, `s32u16`, `s32u32`, `s32u64`, `s64s16`, `s64s32`, `s64s64`, `s64u16`, plus 20 more.

## Control Flow
The exercised flow includes explicit returns (32). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: shift-assign1
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 204 non-empty line(s); representative text: `s16s16:`.
