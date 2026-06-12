# Research: sources/sparse/validation/linear/label-stmt-dropped.c

## Purpose
`sources/sparse/validation/linear/label-stmt-dropped.c` is a Sparse validation fixture for label scoping, attributes, and statement-expression integration. The harness names the scenario `label-stmt-dropped`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `bad`.
- Objects/globals touched by the test: `r`.

## Control Flow
The exercised flow includes conditional branches (`if`: 1); labels/gotos (labels: 1, `goto`: 1); explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: label-stmt-dropped
- `check-command`: test-linearize $file
- Additional harness directives: `check-output-contains`.
