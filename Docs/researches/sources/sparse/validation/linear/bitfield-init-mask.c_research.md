# Research: sources/sparse/validation/linear/bitfield-init-mask.c

## Purpose
`sources/sparse/validation/linear/bitfield-init-mask.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield initializer mask`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `struct bfu`.
- Functions or callable symbols: `bfu_init_00_11`, `bfu_init_20_23`.
- Objects/globals touched by the test: `bfu`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -fdump-ir=linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bitfield initializer mask
- `check-command`: test-linearize -fdump-ir=linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`.
