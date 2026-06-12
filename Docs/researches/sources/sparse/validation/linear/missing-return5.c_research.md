# Research: sources/sparse/validation/linear/missing-return5.c

## Purpose
`sources/sparse/validation/linear/missing-return5.c` is a Sparse validation fixture for missing return diagnostics and CFG termination. The harness names the scenario `missing/undef return`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`, `bar`.

## Control Flow
The exercised flow includes conditional branches (`if`: 2); explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl -fdump-ir=linearize $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: missing/undef return
- `check-command`: test-linearize -Wno-decl -fdump-ir=linearize $file
- Additional harness directives: `check-output-excludes`.
