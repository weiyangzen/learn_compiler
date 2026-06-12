# Research: sources/llvm-project/mlir/test/lib/Dialect/GPU/TestGpuRewrite.cpp

## Purpose
Collects GPU rewrite and subgroup-reduction lowering test passes, including shuffle and AMD DPP lowering modes.

## Important APIs/Data Structures
- `TestGpuRewritePass` applies general GPU rewrite patterns.
- `TestGpuSubgroupReduceLoweringPass` exposes options `expand-to-shuffles` and `target`.
- Uses pattern population APIs for subgroup IDs, subgroup reductions, clustered reductions, DPP, and shuffle forms.

## Control Flow
The rewrite pass greedily applies GPU rewrite patterns. The subgroup pass selects a lowering strategy from options, populates the corresponding pattern set, and applies it greedily to the function/module operation.

## Dependencies
- AMDGPU dialect/utils, Arith, Func, GPU transform passes, Index dialect, PatternMatch, and greedy rewrite driver.

## Integration Points
- Registered by `registerTestGpuLoweringPasses()`.
- Provides test hooks for GPU dialect lowering behavior without requiring a full backend pipeline.

## Risks
- Target-specific lowering (`amdgpu`/shuffle modes) can diverge significantly, so option coverage is important.
- Greedy rewrites may obscure intermediate subgroup operations.

## Test/Build Signals
Test signal is GPU subgroup/rewrite operations lowered to target-specific or shuffle-based IR.
