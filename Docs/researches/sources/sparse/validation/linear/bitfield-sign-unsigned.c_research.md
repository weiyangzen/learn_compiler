# Research: sources/sparse/validation/linear/bitfield-sign-unsigned.c

## Purpose
`sources/sparse/validation/linear/bitfield-sign-unsigned.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield-sign-unsigned`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `getf`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -fdump-ir=linearize -funsigned-bitfields $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bitfield-sign-unsigned
- `check-command`: test-linearize -fdump-ir=linearize -funsigned-bitfields $file
- Additional harness directives: `check-output-contains`.
