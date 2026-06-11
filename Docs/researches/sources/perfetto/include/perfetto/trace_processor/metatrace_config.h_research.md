# Research: sources/perfetto/include/perfetto/trace_processor/metatrace_config.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/metatrace_config.h`
Defines metatracing category bitmasks and a small `MetatraceConfig` struct. Key symbols are `MetatraceCategories` bit flags (`QUERY_TIMELINE`, `QUERY_DETAILED`, `FUNCTION_CALL`, `DB`, `API_TIMELINE`, plus `NONE` and `ALL`) and default config values favoring high-level timeline tracing. It has no external dependencies besides basic integer types and is used by `TraceProcessor::EnableMetatrace`. Risk is low; the main study point is that metatrace is intentionally category-partitioned by frequency/cost.
