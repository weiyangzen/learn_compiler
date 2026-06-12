# Research: sources/sparse/validation/linear/missing-insn-size.c

## Purpose
`sources/sparse/validation/linear/missing-insn-size.c` is a Sparse validation fixture for missing insn size validation behavior. The harness names the scenario `missing instruction's size`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: missing instruction's size
- `check-command`: test-linearize $file
- Additional harness directives: `check-description`, `check-output-contains`, `check-output-excludes`.
