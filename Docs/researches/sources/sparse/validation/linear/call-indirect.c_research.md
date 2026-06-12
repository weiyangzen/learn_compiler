# Research: sources/sparse/validation/linear/call-indirect.c

## Purpose
`sources/sparse/validation/linear/call-indirect.c` is a Sparse validation fixture for call instruction generation and function pointer lowering. The harness names the scenario `indirect calls`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Functions or callable symbols: `gg`, `g0`, `g1`, `g2`, `g3`.

## Control Flow
The exercised flow includes explicit returns (5). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: indirect calls
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
