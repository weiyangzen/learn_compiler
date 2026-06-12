# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCIfClauseLowering.cpp

## Purpose
Lowers `if` clauses on OpenACC compute constructs into an `scf.if` with a device path and a host fallback path. It targets `acc.parallel`, `acc.kernels`, and `acc.serial` inside a function.

## Important APIs/data structures
The pass is `ACCIfClauseLowering`. It uses `scf::IfOp`, `IRRewriter`, `IRMapping`, `OpenACCSupport`, `populateACCHostFallbackPatterns`, `applyOpPatternsGreedily`, OpenACC data-entry/data-exit op categories, and `wrapMultiBlockRegionWithSCFExecuteRegion`.

## Control Flow
For each compute op with `getIfCond`, the pass collects defining data-entry ops, corresponding exit ops, firstprivate/private/reduction clause ops, and creates an `scf.if`. The then-region clones entry ops, private-like ops, the compute op with the if operand cleared, and exit ops. The else-region takes the original single-block body or wraps a multi-block body in `scf.execute_region`, replaces the terminator with `scf.yield`, and applies host fallback patterns. Original compute and clause ops are queued for erase, with host uses of ACC values rewritten to host variables.

## Dependencies
Depends on OpenACC transforms, OpenACC loop utilities, SCF dialect, Func dialect, greedy pattern rewriting, and `OpenACCSupport` diagnostics.

## Integration Points
Uses the host-specialization pattern population from `ACCSpecializeForHost.cpp`. It should run before destructive device-only specialization and after data/private clause ops have been represented explicitly enough to clone.

## Risks
The pass clones data ops instead of moving them, then manually erases originals; missed users or unusual ownership can invalidate assumptions. Data exit discovery follows users of entry ops and may duplicate or reorder exits in complex IR. Multi-block host fallback depends on correct `scf.execute_region` wrapping. Failed host conversion emits NYI but does not directly fail the pass.

## Test/build signals
Tests should verify each compute construct, single- and multi-block regions, data clause cloning, private/firstprivate/reduction operands, erasure order, and fallback conversion. Build linkage is provided by `MLIROpenACCTransforms` plus SCF.
