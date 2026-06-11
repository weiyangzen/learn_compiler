# Research: sources/perfetto/src/trace_processor/importers/perf/record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/record.h`
Purpose: defines the minimally parsed perf record object carried from tokenization into later sorting/parsing stages. Important symbols: `GetCpuMode`, `has_trailing_sample_id`, `mmap_has_build_id`, `time_offset`, and fields `session`, `attr`, `header`, `payload`. Dependencies/integration: `PerfDataTokenizer` fills this struct, AUX/MMAP parsers consume it, and later record parsing depends on its attr/session linkage. Risks/study notes: helper behavior changes materially when `attr` is null (for user-type records or unresolved attrs), so downstream code has to treat attr-less records as a real case rather than an error-only state.
