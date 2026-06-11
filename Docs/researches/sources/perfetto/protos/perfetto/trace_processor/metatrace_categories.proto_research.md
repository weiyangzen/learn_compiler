# Research: sources/perfetto/protos/perfetto/trace_processor/metatrace_categories.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/metatrace_categories.proto`
Purpose: enum bitmask for trace-processor metatracing categories. Important symbols: `MetatraceCategories` values like `QUERY_TIMELINE`, `FUNCTION_CALL`, `DB`, plus aliases `NONE` and `ALL`. Integration role: used by trace-processor RPC config (`EnableMetatraceArgs`). Risks/study: comments say it must stay in sync with C++ enum definitions.
