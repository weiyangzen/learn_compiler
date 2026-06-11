# Research: sources/perfetto/src/profiling/smaps/BUILD.gn

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/smaps/BUILD.gn`
Builds the `smaps` profiling parser as a `source_set` and its unit tests. Runtime deps show the feature serializes into trace protos and depends on base utilities plus protozero; tests additionally pull generated config/trace C++ protos and gtest/gmock. Integration role is library packaging only. Notable detail: copyright year is `2026`, matching the new smaps feature timeline.
