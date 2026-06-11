# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WaitingOnGraphTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WaitingOnGraphTest.cpp`
- Purpose: unit-tests the ORC `WaitingOnGraph` dependency graph, including low-level set/map helpers, super-node building, graph simplification, emission of ready/failed work, failure propagation, and op-stream record/replay.
- Important symbols: `ElementSetTest`, `ContainerElementsMapTest`, `WaitingOnGraphTest`; aliases around `WaitingOnGraph<uintptr_t, uintptr_t>`; helper accessors into internal state (`Defs`, `Deps`, pending SNs, `ElemToSN`); `ExternalStateGetter` models externally ready/failed elements through `Ready` and `Failed`.
- Dependencies: `WaitingOnGraph.h`, `WaitingOnGraphOpReplay.h`, LLVM error test helpers, `gtest`; tests live in `llvm::orc::detail` to reach internals.
- Integration role: validates ORC JIT dependency scheduling semantics, especially coalescing of equal dependency sets, self-dependency elimination, cycle simplification, pending-node merging, failure cascading, and serialized op replay.
- Risks: strong white-box coupling to internal fields (`PendingSNs`, `Defs`, `Deps`) means refactors can break tests without semantic regressions; `uintptr_t` IDs keep tests simple but hide type-specific issues; `EXPECT_EQ(ER2.Failed.size(), 0U)` near the end of `Emit_ZigZag` appears to assert the prior emit, not `ER3`.
- Study notes: read in layers: helper container tests first, then `SuperNodeBuilder`, then `simplify`, then `emit/fail`, then `RecordAndReplay`; `Emit_ReEmit` documents a concrete stale-map bug regression and is especially useful for understanding lifetime invariants.
