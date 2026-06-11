# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_views_extractor.h`
Purpose: declares the `ExtractViewsTopToBottom` helper for the viewcapture importer. Important symbols are the `SnapshotDecoder` and `ViewDecoder` aliases and the exported function signature. Integration is narrow: callers hand in a pbzero snapshot decoder and receive copied/moved decoders back. Risks/study: the decoder aliases live in an anonymous namespace inside a header, which gives each translation unit its own internal-linkage aliases; harmless here, but unusual style for a public header.
