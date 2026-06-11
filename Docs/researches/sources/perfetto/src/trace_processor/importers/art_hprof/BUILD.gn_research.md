# Research: sources/perfetto/src/trace_processor/importers/art_hprof/BUILD.gn

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/BUILD.gn`
- Purpose: GN target for ART HPROF heap-dump importing.
- Important symbols/config: `art_hprof` source set includes graph model/builder/resolver/parser/types; depends on common importer infra, storage, tables, and `trace_blob_view_reader`.
- Integration role: packages the full heap-graph import pipeline into one linkable module.
- Risks/study notes: no dedicated tests are visible in this subset, so correctness assurance here depends on in-code stats/error counters and external integration tests.
