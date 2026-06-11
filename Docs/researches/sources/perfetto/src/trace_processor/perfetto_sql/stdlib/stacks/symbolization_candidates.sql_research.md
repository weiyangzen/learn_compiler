# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/symbolization_candidates.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/stacks/symbolization_candidates.sql`
- Purpose: find unsymbolized `(module, build_id, rel_pc)` frames per process. Symbols: `_to_breakpad_module` for Chrome/WebView build-id conversion and `_stacks_symbolization_candidates`; deps include `stacks.cpu_profiling`, `heap_profile_allocation`, stack-profile tables. Integration: supports offline/next-step symbolization tooling. Risks/study notes: only considers frames with non-empty `build_id`; Breakpad conversion is path-pattern based and Chrome-specific.
