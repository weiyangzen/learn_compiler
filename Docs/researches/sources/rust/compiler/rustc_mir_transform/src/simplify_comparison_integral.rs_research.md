# Research: sources/rust/compiler/rustc_mir_transform/src/simplify_comparison_integral.rs

## Purpose
This opt-level-2 pass rewrites boolean switches on integral equality/inequality comparisons into direct switches on the compared integral value.

## Important APIs/Data Structures
The pass type is `SimplifyComparisonIntegral`. Internal structures are `OptimizationFinder` and `OptimizationInfo<'tcx>`. It relies on `SsaLocals`, `SwitchTargets`, `Scalar`, `BinOp::{Eq, Ne}`, and MIR operands/places.

## Control Flow
`run_pass` builds SSA information and gathers optimizations. Each candidate is a `SwitchInt` on an SSA boolean local assigned by `Eq` or `Ne` against an integral/char constant. The pass converts the constant scalar into target bits using layout size, swaps true/false target ordering as needed, removes or adjusts the comparison statement, moves `StorageDead` for the switched-on local into successor blocks if necessary, and replaces the terminator with `SwitchInt` on the original integral place.

## Dependencies
The file depends on layout queries, scalar constant extraction, stable-offset checks on places, and `crate::ssa::SsaLocals`.

## Integration Points
It prepares MIR for better codegen by restoring switch-like structure after high-level comparisons produce booleans. Later cleanup can remove nopped statements and redundant storage markers.

## Risks
The optimization is limited to SSA, stable-offset places to avoid switching on modified data. Pointer scalars are skipped. Storage-dead movement is necessary to avoid ending storage before the new switch reads the value.

## Test/Build Signals
Signals include MIR optimization tests for `match x == C` and `match x != C`, char/integral constants, storage-lifetime preservation, and validation of generated `SwitchInt` targets.
