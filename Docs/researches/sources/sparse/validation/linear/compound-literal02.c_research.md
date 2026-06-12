# Research: sources/sparse/validation/linear/compound-literal02.c

## Purpose
`sources/sparse/validation/linear/compound-literal02.c` is a Sparse validation fixture for compound literal lifetime and lowering. The harness names the scenario `compound-literal02.c`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `struct bfs`.
- Functions or callable symbols: `bar`.
- Objects/globals touched by the test: `bf`.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: compound-literal02.c
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`.
