# Research: sources/llvm-project/llvm/unittests/Analysis/InlineCostTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/InlineCostTest.cpp`
Purpose: tests extraction of `InlineCostFeatures` from a call site, including specific SROA-related feature accounting.

Important symbols/configuration:
- `getCallInFunction` finds the first `CallBase` in a function.
- `getInliningCostFeaturesForCall` builds local `ModuleAnalysisManager`/`FunctionAnalysisManager`, registers `TargetIRAnalysis`, `AssumptionAnalysis`, proxy analyses, and `PassInstrumentationAnalysis`, then calls `getInliningCostFeatures`.
- `InlineCostFeatureIndex::sroa_savings` and `sroa_losses` are explicitly checked.

Dependencies:
- `llvm/Analysis/InlineCost.h` and `InlineModelFeatureMaps.h`.
- Target/assumption analyses and pass manager plumbing are required even for a small unit test.
- Inline IR parsing via `parseAssemblyString`.

Integration role:
- Verifies that the inline cost model’s feature extraction path is runnable in isolation and that SROA heuristics contribute expected feature values.
- Acts as a regression test for analysis-manager setup needed by inline-cost feature collection.

Risks:
- Assumes specific default cost constants (`DefaultInstCost = 5`, `DefaultAllocaCost = 0`), so cost-model tuning can break these tests.
- `getCallInFunction` returns the first call only; test IR must keep call ordering simple.

Study notes:
- The SROA tests model both “savings” and “losses” by whether the pointer escapes through `prevent_sroa`.
- Running `ModulePassManager` just to seed analysis proxies is an important detail if reproducing this setup elsewhere.
