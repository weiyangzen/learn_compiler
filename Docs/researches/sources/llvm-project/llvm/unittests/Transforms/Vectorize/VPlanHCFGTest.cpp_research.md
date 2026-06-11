# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanHCFGTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanHCFGTest.cpp`
- Purpose: regression-tests hierarchical CFG construction from real loop IR into `VPlan`, plus conversion of generic `VPInstruction`s into more specific recipe classes.
- Coverage/integration: `buildVPlan`/`buildVPlan0` output is inspected for block topology, recipe sequence, operand wiring, and DOT printing for single-exit and multi-exit loops; `VPlanTransforms::tryToConvertVPInstructionsToVPRecipes` is checked to rewrite the vector-body instruction stream into typed recipes like `VPWidenPHIRecipe`, `VPWidenGEPRecipe`, and `VPWidenMemoryRecipe`.
- Risks/study notes: string-equality checks against full DOT dumps are high-signal but fragile to harmless printer changes; this file is a good map of expected VPlan HCFG shape after canonical IV, middle block, and scalar epilogue construction.
