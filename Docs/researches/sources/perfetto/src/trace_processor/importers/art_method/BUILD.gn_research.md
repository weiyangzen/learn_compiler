# Research: sources/perfetto/src/trace_processor/importers/art_method/BUILD.gn

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/BUILD.gn`
- Purpose: GN targets for ART method tracing import.
- Important symbols/config: splits a tiny `art_method_event` source set from the main `art_method` source set; main target includes parser plus both legacy and v2 tokenizers.
- Dependencies/integration: links against sorter, common importer infra, storage/types, and `trace_blob_view_reader`; pulls protobuf zero enums for clock IDs.
- Risks/study notes: presence of both `art_method_tokenizer` and `art_method_v2_tokenizer` indicates two wire formats must coexist.
