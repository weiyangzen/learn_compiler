# Research: sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.cc`
- Purpose: parses ZIP archives and either treats them as Android bugreports or decompresses each member and forwards it as an ordered inner trace.
- Important symbols/config: `zip_reader_.TakeFiles()`, `AndroidBugreportReader::IsAndroidBugReport`, per-member `GuessTraceType`, and deterministic ordering via `ArchiveEntry`.
- Dependencies/integration: uses `util::ZipReader`, `ForwardingTraceParser`, `trace_file_tracker`, and optional `AndroidBugreportReader`.
- Risks/study notes: current implementation decompresses members into an intermediate `std::vector<uint8_t>` then copies again into `TraceBlob`, explicitly noted as inefficient; compressed size, not uncompressed size, is stored in `trace_file_tracker`.
