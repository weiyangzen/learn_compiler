# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/LegalizeDataValues.cpp

## Purpose
Rewrites uses of host values to ACC/device values, or the reverse, inside OpenACC regions according to data/private/reduction clause operands.

## Important APIs/data structures
The pass is `LegalizeDataValuesInRegion`. It uses `collectVars`, `replaceAllUsesInAccComputeRegionsWith`, `replaceAllUsesInUnstructuredComputeRegionWith`, `collectAndReplaceInRegion`, `DominanceInfo`, `PostDominanceInfo`, and OpenACC operation categories.

## Control Flow
The function pass walks compute constructs, loops, optionally structured data constructs, and declare-enter ops. It collects `(var, accVar)` pairs from relevant operands, chooses direction using the `hostToDevice` option, and replaces uses in the target region. For `acc.data` and `acc.declare`, replacement is limited to nested compute regions. For unstructured `declare_enter`, it computes dominance/post-dominance and only rewrites compute-region uses dominated by entry and post-dominated by an exit.

## Dependencies
Depends on Func, OpenACC dialect, dominance analyses, pass infrastructure, and region utilities.

## Integration Points
Used after clause materialization or data mapping creation to ensure region bodies refer to the correct host/device SSA values. The `applyToAccDataConstruct` option extends scope to structured data constructs.

## Risks
Dominance info is only initialized on demand for declare-enter handling. Replacement for structured data constructs is intentionally limited, so non-compute uses remain unchanged. Correctness depends on `acc::getVar` and `acc::getAccVar` being available for all collected operands.

## Test/build signals
Tests should cover host-to-device and reverse directions, parallel/serial/kernels/loop operands, structured data construct gating, declare-enter/exit domination, and cases where no replacement should occur.
