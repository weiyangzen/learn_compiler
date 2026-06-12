# Research: sources/sparse/validation/optim/binops-same-args.c

## Purpose
`sources/sparse/validation/optim/binops-same-args.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `double-unop`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `u32`.
- Functions or callable symbols: `ssub`, `usub`, `sdiv`, `udiv`, `smod`, `umod`, `seq`, `sne`, `slt`, `sgt`, `sle`, `sge`, `ueq`, `une`, `ult`, `ugt`, plus 5 more.

## Control Flow
The exercised flow includes explicit returns (21). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: double-unop
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-contains`, `check-output-excludes`.
