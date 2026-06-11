# Research: sources/llvm-project/llvm/unittests/Transforms/IPO/FunctionSpecializationTest.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/IPO/FunctionSpecializationTest.cpp`
Purpose: cost-model tests for `FunctionSpecializer` and its `InstCostVisitor`.

Important symbols: helper `removeSSACopy`, fixture `FunctionSpecializationTest`, `getSpecializerFor`, `getCodeSizeSavings`, and `getLatencySavings`. The tests drive savings estimation for specialization of arguments through `switch`, conditional branches, `select`, miscellaneous IR (`icmp`, `zext`, `gep`, `freeze`, intrinsic calls), PHIs, and binary operators.

Dependencies/integration: depends on a large analysis stack (`TTI`, `TLI`, `BFI`, `BPI`, dominators, loop info, assumptions) plus `SCCPSolver` to seed known constants. Integration role is to freeze the heuristics that the function-specialization pass uses when deciding whether constant-propagation-driven clones are worthwhile.

Risks: cost-model tests are inherently target-analysis-sensitive; changes in `TargetTransformInfo` or block frequency computation can alter expected costs. The manual accumulation in `KnownConstants` means the test’s latency baseline only covers instructions marked by the test helper.

Study notes: the file is best read as a catalog of what the visitor considers simplifiable when one argument becomes constant. `PhiNode` is especially important because it separates direct savings from “pending PHI” savings.
