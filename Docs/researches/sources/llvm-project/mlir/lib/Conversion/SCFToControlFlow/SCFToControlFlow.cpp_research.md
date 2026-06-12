# Research: sources/llvm-project/mlir/lib/Conversion/SCFToControlFlow/SCFToControlFlow.cpp

## Purpose
Lowers structured SCF operations into explicit CFG form using `cf` branches, `cf.cond_br`, `cf.switch`, and arithmetic comparisons. It removes high-level SCF flow constructs while preserving SSA values through block arguments.

## Important APIs/data structures
Pattern classes include `ForLowering`, `IfLowering`, `ExecuteRegionLowering`, `ParallelLowering`, `WhileLowering`, `DoWhileLowering`, `IndexSwitchLowering`, and `ForallLowering`. Public API `populateSCFToControlFlowConversionPatterns` registers them. `propagateLoopAttrs` carries LLVM loop metadata to latch branches.

## Control Flow
`scf.for` splits blocks into init, condition, body, and continuation; loop-carried values become condition block arguments. `scf.if` inlines then/else regions and routes yields through a continuation or result block. `execute_region` branches into its region and rewrites yields to continuation branches. `parallel` becomes nested `scf.for` loops before later lowering. `while` inlines before/after regions into a loop CFG, with a do-while fast path for forwarding after regions. `index_switch` becomes `cf.switch` after inlining case/default regions. `forall` delegates to `forallToParallelLoop`.

## Dependencies
Uses Arith, ControlFlow, LLVM dialect attributes, SCF dialect/transforms, dialect conversion, pattern rewriting, and pass infrastructure.

## Integration Points
The pass marks SCF flow ops illegal and applies partial conversion. It supports pipelines that need CFG before lower-level dialect conversion or LLVM lowering.

## Risks
Block splitting and region inlining are sensitive to terminator assumptions. `ParallelLowering` expects an `scf.reduce` terminator. `IndexSwitchLowering` casts the index to i64, which is intentional for case values but affects downstream type expectations. Pattern rollback is configurable.

## Test/build signals
Tests should verify dominance of yielded values, loop metadata propagation, unsigned `scf.for` comparison, do-while prioritization, reductions in `scf.parallel`, result-producing `if` and `index_switch`, and failure handling for unsupported shapes.
