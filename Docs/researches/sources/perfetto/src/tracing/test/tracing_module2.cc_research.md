# Research: sources/perfetto/src/tracing/test/tracing_module2.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/tracing_module2.cc`
Second translation unit sharing the same category registry from `tracing_module_categories.h`. Its only job is proving one category list works across compilation units, so `EmitTrackEvents2` mirrors the first module’s event patterns.
