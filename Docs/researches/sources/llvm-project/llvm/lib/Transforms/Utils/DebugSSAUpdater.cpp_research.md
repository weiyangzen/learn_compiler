# Research: sources/llvm-project/llvm/lib/Transforms/Utils/DebugSSAUpdater.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/DebugSSAUpdater.cpp`
- Purpose: SSA reconstruction utility specialized for debug value locations rather than IR `Value`s, plus helpers for building variable live-range tables.
- Important symbols: `DbgValueDef`, `DbgSSAPhi`, `DebugSSAUpdater`, `SSAUpdaterTraits<DebugSSAUpdater>`, `DbgValueRangeTable::addVariable`, `SSAValueNameMap::addValue`.
- Dependencies: uses CFG traversal, debug record APIs, `SSAUpdaterImpl`, and scope/inlining metadata (`DIScope`, `DILocation`, `DILocalVariable`). Debug SSA blocks/phis are abstract wrappers, not real IR PHIs.
- Integration role: supports debug info salvage and range reconstruction when transforms rewrite SSA and need updated variable-location coverage.
- Risks: notable limitation comments remain: no `#dbg_assign` support in range discovery, fragment handling for declare-style variables is incomplete, and PHI-like debug merging can become subtle in loops/self-referential cases.
- Study notes: `DebugSSAUpdater` only solves availability of debug locations; `DbgValueRangeTable::addVariable` is the higher-level consumer that scans a function, seeds per-block values, queries live-ins, and emits instruction-range-to-location mappings.
