# Research: sources/sparse/validation/optim/multi-phisrc.c

## Purpose
`sources/sparse/validation/optim/multi-phisrc.c` is a Sparse validation fixture for multi-input or multi-typedef parsing behavior. The harness names the scenario `multi-phisrc`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Functions or callable symbols: `fun`, `foo`.

## Control Flow
The exercised flow includes conditional branches (`if`: 2); switch dispatch (`switch`: 1, `case`: 2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: multi-phisrc
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
