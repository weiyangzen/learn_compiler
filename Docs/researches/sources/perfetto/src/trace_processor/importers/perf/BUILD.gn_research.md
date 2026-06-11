# Research: sources/perfetto/src/trace_processor/importers/perf/BUILD.gn

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/BUILD.gn`
Purpose: defines the build graph for the perf importer stack. Important configuration: `source_set("record")` packages low-level perf-record types; `source_set("perf")` packages tokenization/parsing/tracking and publicly depends on `:record`; `perfetto_unittest_source_set("unittests")` builds selected tests. Dependencies/integration: the targets pull in Perfetto base libs, proto zero-copy decoders, storage/tables/types utilities, and common importer infrastructure. Risks/study notes: the visible unittest target only includes a subset of the perf sources, so some files in this manifest have no adjacent test target here.
