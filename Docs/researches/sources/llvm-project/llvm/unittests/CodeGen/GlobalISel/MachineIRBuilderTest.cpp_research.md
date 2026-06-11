# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/MachineIRBuilderTest.cpp

Source group: `group-007233-eef51c251255`
Grouped report: `Docs/researches/groups/group-007233-eef51c251255_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/MachineIRBuilderTest.cpp`
- Purpose: API-level tests for `MachineIRBuilder`, checking that builder convenience methods emit the expected generic MIR and that invalid builder uses assert in debug builds.
- Important symbols: `MachineIRBuilder` methods such as `buildConstant`, `buildFConstant`, `buildUnmerge`, `buildFAdd`/`buildFMA`/`buildFAbs`, `buildIntrinsic`, `buildXor`/`buildNot`, bit-count builders, cast builders, min/max/abs builders, atomic RMW builders, `buildMergeLikeInstr`, overflow/carry builders, bitfield extract, FP environment ops, and subvector extract/insert helpers.
- Dependencies/integration: built on `GISelMITest` and validated with `CheckMachineFunction`; this file is mostly about front-door construction APIs that later feed the legalizer and other GlobalISel passes.
- Notable configuration/behavior: many tests confirm type-driven opcode selection (`G_BUILD_VECTOR` vs `G_MERGE_VALUES` vs `G_CONCAT_VECTORS`), fast-math flag preservation on FP builders, and debug-only death tests for mismatched sizes or invalid vector/subvector relationships.
- Risks: these are exact textual MIR expectations, so harmless formatting or builder canonicalization changes can churn tests; death tests are debug-only and do not protect release builds; builder coverage is broad but shallow per opcode.
- Study notes: this file is a practical map of the `MachineIRBuilder` surface area. The most instructive parts are the merge-like helpers and the subvector extract/insert tests because they encode the type invariants the rest of GlobalISel expects.
