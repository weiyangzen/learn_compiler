# Research: sources/perfetto/src/trace_processor/metrics/sql/android/unsymbolized_frames.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/unsymbolized_frames.sql`
- Purpose: emits proto records for stack frames still lacking symbolization metadata.
- Important symbols: backward-compat view `mangled_stack_profile_mapping`; `unsymbolized_frames_view` over `_stacks_symbolization_candidates`; final `unsymbolized_frames_output`.
- Dependencies/integration: imports `stacks.symbolization_candidates`; output is useful for external symbol servers or post-processing pipelines.
- Risks/study notes: distinctness is by `(module, build_id, rel_pc)`; `google_lookup_id` falls back to `build_id`, which may be insufficient for some symbolization ecosystems.
