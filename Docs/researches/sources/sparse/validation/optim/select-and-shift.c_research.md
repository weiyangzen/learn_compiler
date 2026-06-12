# Research: sources/sparse/validation/optim/select-and-shift.c

## Purpose
`sources/sparse/validation/optim/select-and-shift.c` is a Sparse validation fixture for shift expression typing and optimization. The harness names the scenario `select-and-shift`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Macros: `S1`, `S2`, `S`, `A`, `B`.
- Functions or callable symbols: `foo`, `bar`.

## Control Flow
The exercised flow includes explicit returns (2). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.

## Test/Build Signals
- `check-name`: select-and-shift
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-returns`.
