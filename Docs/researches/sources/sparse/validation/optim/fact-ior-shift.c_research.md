# Research: sources/sparse/validation/optim/fact-ior-shift.c

## Purpose
`sources/sparse/validation/optim/fact-ior-shift.c` is a Sparse validation fixture for shift expression typing and optimization. The harness names the scenario `fact-ior-shift`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `uint`, `sint`.
- Functions or callable symbols: `fact_ior_shl`, `fact_ior_lsr`, `fact_ior_asr`.

## Control Flow
The exercised flow includes explicit returns (3). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: fact-ior-shift
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
