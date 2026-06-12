# Research: sources/sparse/validation/linear/fp-vs-ptrcast.c

## Purpose
`sources/sparse/validation/linear/fp-vs-ptrcast.c` is a Sparse validation fixture for cast semantics and conversion instruction selection. The harness names the scenario `fp-vs-ptrcast`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- The file exposes a compact parser/preprocessor fixture rather than reusable APIs; its important surface is the exact token sequence fed to Sparse.

## Control Flow
The exercised flow includes explicit returns (1). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: fp-vs-ptrcast
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`, `check-output-excludes`.
