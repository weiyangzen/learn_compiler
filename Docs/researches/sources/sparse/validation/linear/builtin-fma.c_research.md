# Research: sources/sparse/validation/linear/builtin-fma.c

## Purpose
`sources/sparse/validation/linear/builtin-fma.c` is a Sparse validation fixture for builtin function recognition and lowering. The harness names the scenario `builtin-fma`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `fma`, `__builtin_fma`.
- Builtins: `__builtin_fma`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: builtin-fma
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 5 non-empty line(s); representative text: `fma:`.
