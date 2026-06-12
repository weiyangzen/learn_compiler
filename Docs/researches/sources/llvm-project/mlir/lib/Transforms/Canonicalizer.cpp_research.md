# Research: sources/llvm-project/mlir/lib/Transforms/Canonicalizer.cpp

## Purpose
This file implements the canonicalizer pass, which applies dialect and operation canonicalization patterns using MLIR's greedy rewrite driver.

## Important APIs/data structures
`Canonicalizer` derives from generated `impl::CanonicalizerPassBase<Canonicalizer>`. It stores a `GreedyRewriteConfig` and a shared `FrozenRewritePatternSet`. The explicit factory `createCanonicalizerPass(const GreedyRewriteConfig &, ArrayRef<std::string>, ArrayRef<std::string>)` builds configured instances.

## Control Flow
Construction copies config values into pass options. `getDependentDialects` preloads dialects named by `filterDialects`. `initialize` reconstructs the greedy config from pass options, builds an allowed dialect set, collects canonicalization patterns from loaded dialects and registered operations, and freezes them with enabled/disabled pattern filters. `runOnOperation` applies patterns greedily and only signals failure on non-convergence when `testConvergence` is enabled.

## Dependencies
It depends on dialect registry support, pass infrastructure, greedy pattern rewriting, dense sets, and generated pass declarations.

## Integration Points
Dialects and operations provide canonicalization patterns through their standard hooks. Pipelines can configure traversal, simplification level, rewrite limits, CSE between iterations, dialect filters, and pattern filters through pass options or factory arguments.

## Risks
Only loaded dialects and registered operations contribute patterns; missing dialect registration means missing canonicalization. Non-convergence is normally best-effort and not a failure, which can hide rewrite cycles unless `testConvergence` is set. Filtered dialects are asserted to have been preloaded.

## Test/build signals
Tests should cover dialect and op pattern collection, enabled/disabled filters, filtered dialect preloading, rewrite limits, CSE-between-iterations option behavior, and convergence-test failure. Build requires generated pass options and greedy rewrite support.
