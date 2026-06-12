# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineLoopInvariantCodeMotion.cpp

## Purpose
This file implements affine loop invariant code motion for `affine.for` loops. It hoists loop-invariant operations from affine loop bodies to just before the loop, with special affine memory-op handling.

## Important APIs/data structures
The pass class is `LoopInvariantCodeMotion`, derived from `AffineLoopInvariantCodeMotionBase`. Core helpers are `isOpLoopInvariant`, `areAllOpsInTheBlockListInvariant`, and `checkInvarianceOfNestedIfOps`. The analysis tracks `opsWithUsers` and `opsToHoist` in `SmallPtrSet`s, uses `getConstantTripCount`, `getAffineForIVs`, `isMemoryEffectFree`, `isPure`, and affine read/write interfaces.

## Control Flow
`runOnOperation` walks affine loops and calls `runOnAffineForOp`. For each loop, the pass computes whether the trip count is statically positive. It scans body ops, skipping `AffineYieldOp`; side-effecting non-pure ops are only considered when the loop is guaranteed to execute. `isOpLoopInvariant` recursively verifies nested affine if/for/parallel regions, rejects uses of the induction variable or region iter args, checks dependencies on non-hoisted producers, and applies special checks for affine reads/writes to the same memref inside the loop nest. Hoistable ops are collected and then moved before the loop.

## Dependencies
The pass depends on affine loop analysis and utilities, func ops, side-effect interfaces, and affine read/write interfaces. It uses generated pass base declarations from `Passes.h.inc`.

## Integration Points
`createAffineLoopInvariantCodeMotionPass` exposes the pass for `func::FuncOp` pipelines. The pass interacts with affine memory operations and can prepare code for simplification, scalar replacement, or lowering by moving invariant computation out of loops.

## Risks
The file documents an important soundness risk: special affine read/write handling lacks alias analysis and is therefore potentially unsound. Hoisting side-effectful ops is guarded by positive static trip counts, but affine memory effects still rely on conservative same-memref user checks rather than full alias reasoning. Nested region invariance is all-or-nothing, so opportunities inside partially invariant nested regions may be missed.

## Test/build signals
Tests should include pure invariant arithmetic, loop-variant operands, region iter args, zero or dynamic trip counts with side effects, nested affine if/for/parallel regions, and memory read/write cases with conflicting stores. Build coverage requires affine analysis and side-effect interface linkage.
