# Research: sources/sparse/validation/linear/cast-constant-to-float.c

## Purpose
`sources/sparse/validation/linear/cast-constant-to-float.c` is a Sparse validation fixture for cast semantics and conversion instruction selection. The harness names the scenario `cast-constant-to-float`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `uint`, `ulong`.
- Functions or callable symbols: `f1`, `f2`, `f3`.

## Control Flow
The exercised flow includes explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: cast-constant-to-float
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 15 non-empty line(s); representative text: `f1:`.
