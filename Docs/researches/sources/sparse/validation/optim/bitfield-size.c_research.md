# Research: sources/sparse/validation/optim/bitfield-size.c

## Purpose
`sources/sparse/validation/optim/bitfield-size.c` is a Sparse validation fixture for bit-field layout, signedness, and access lowering. The harness names the scenario `bitfield size`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct bfu`, `struct bfs`.
- Functions or callable symbols: `get__bfu_a`, `get__bfu_b`, `get_pbfu_a`, `get_pbfu_b`, `get__bfs_a`, `get__bfs_b`, `get_pbfs_a`, `get_pbfs_b`.

## Control Flow
The exercised flow includes explicit returns (8). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bitfield size
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
