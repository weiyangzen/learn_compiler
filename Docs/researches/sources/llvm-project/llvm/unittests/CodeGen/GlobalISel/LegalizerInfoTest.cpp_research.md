# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerInfoTest.cpp

Source group: `group-007233-eef51c251255`
Grouped report: `Docs/researches/groups/group-007233-eef51c251255_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/LegalizerInfoTest.cpp`
- Purpose: unit tests for `LegalizerInfo` rule resolution, especially the legacy table path plus the modern rule-builder DSL that produces `LegalizeActionStep` decisions.
- Important symbols: custom `operator<<` overloads for `LegalizeAction` and `LegalizeActionStep` to improve gtest diagnostics; `EXPECT_ACTION` macro; rule-builder helpers like `legalFor`, `minScalar`, `maxScalar`, `clampScalar`, `minScalarOrElt`, `widenScalarToNextPow2`, `changeElementCountTo`, `legalForTypesWithMemDesc`, and predicates/mutations from `LegalityPredicates`/`LegalizeMutations`.
- Dependencies/integration: depends on `llvm/CodeGen/GlobalISel/LegalizerInfo.h` and `TargetOpcodes.h`; this is table-generation coverage rather than transformation coverage, and it underpins the behavior later exercised by `LegalizerHelperTest` and `LegalizerTest`.
- What it verifies: scalar/vector RISC-like strategies, multi-type queries (`G_PTRTOINT`), multi-step actions (`Lower` after size adjustment), rule-builder composition, element-count mutations, pointer/vector condition matching, and memory-descriptor alignment legality including a max-alignment edge case.
- Risks: these tests validate action selection only, not that the selected action can actually be executed correctly; builder-rule interactions are subtle, so changing default precedence/order can cause many failures with little local signal.
- Study notes: this file is the best entry point for understanding the legality DSL. The useful mental model is “query type tuple in, `LegalizeActionStep` out,” with separate tests for scalar size, vector element size/count, and memory descriptor constraints.
