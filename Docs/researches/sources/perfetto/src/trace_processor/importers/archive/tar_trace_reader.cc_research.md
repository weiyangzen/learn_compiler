# Research: sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.cc`
- Purpose: parses TAR archives incrementally, buffers member payloads, orders contained traces, and forwards each file to a `ForwardingTraceParser`.
- Important symbols/config: robust size parsing handles octal and base-256 TAR encodings; `Header::GetTarFileType`, `ParseMetadata`, and `ParseContent` drive the state machine; GNU long names (`typeflag 'L'`) are supported.
- Dependencies/integration: relies on `TraceBlobViewReader`, `ArchiveEntry`, `GuessTraceType`, `trace_file_tracker`, and deferred parser creation in `OnPushDataToSorter`.
- Risks/study notes: full member contents are accumulated before forwarding, so large archives can be memory-heavy; parser tolerates heap-dump-like segmentation issues analogously by buffering whole files, but non-regular tar types with nonzero size are rejected.
