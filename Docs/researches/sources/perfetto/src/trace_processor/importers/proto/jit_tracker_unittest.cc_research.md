# Research: sources/perfetto/src/trace_processor/importers/proto/jit_tracker_unittest.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/jit_tracker_unittest.cc`
- Purpose: validates end-to-end JIT cache behavior, including mapping-backed frame interning and deletion semantics on overlapping code loads.
- Key symbols: `JitTrackerTest`, `AddMapping`, tests `BasicFunctionality` and `FunctionOverlapUpdatesDeleteTs`.
- Dependencies/integration: exercises `JitCache`, `MappingTracker`, `StackProfileTracker`, `jit_code`, `jit_frame`, and `stack_profile_frame` tables.
- Risks/study notes: overlap at the code-function level is expected and should retire older code via `estimated_delete_ts`; unresolved old PCs increment `stats::jit_unknown_frame` but still produce fallback frames.
