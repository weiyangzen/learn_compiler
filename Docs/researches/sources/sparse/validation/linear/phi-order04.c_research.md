# Research: sources/sparse/validation/linear/phi-order04.c

## Purpose
`sources/sparse/validation/linear/phi-order04.c` is a Sparse validation fixture for phi node construction, ordering, and cleanup. The harness names the scenario `phi-order04`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `c`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `sparse -vir -flinearize=last $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: phi-order04
- `check-command`: sparse -vir -flinearize=last $file
