# Research: sources/sparse/validation/linear/call-builtin.c

## Purpose
`sources/sparse/validation/linear/call-builtin.c` is a Sparse validation fixture for builtin function recognition and lowering. The harness names the scenario `builtin calls`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `u32`.
- Functions or callable symbols: `ff`, `f0`, `f1`, `f2`, `f3`.
- Builtins: `__builtin_popcount`.

## Control Flow
The exercised flow includes explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: builtin calls
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
