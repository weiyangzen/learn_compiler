# Research: sources/sparse/validation/linear/phi-order02.c

## Purpose
`sources/sparse/validation/linear/phi-order02.c` is a Sparse validation fixture for phi node construction, ordering, and cleanup. The harness names the scenario `phi-order02`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `foo`, `bar`, `baz`, `qux`, `oof`, `rab`, `zab`, `xuq`.

## Control Flow
The exercised flow includes explicit returns (8). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -vir -flinearize=last $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: phi-order02
- `check-command`: sparse -vir -flinearize=last $file
