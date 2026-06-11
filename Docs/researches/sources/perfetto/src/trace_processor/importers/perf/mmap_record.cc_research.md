# Research: sources/perfetto/src/trace_processor/importers/perf/mmap_record.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/mmap_record.cc`
Purpose: parses `PERF_RECORD_MMAP` and `PERF_RECORD_MMAP2` into structured mapping records. Important symbols: `MmapRecord::Parse`, `Mmap2Record::Parse`, `GetBuildId`, `cpu_mode`, `has_build_id`, and the build-ID size check against `kMaxBuildIdSize`. Dependencies/integration: relies on `Record::GetCpuMode`, `Reader`, and `BuildId` utilities; `PerfTracker` later turns these into memory mappings. Risks/study notes: parsing depends on raw struct layout, MMAP2 build ID is only meaningful when the record misc flag says so, and filename parsing assumes a null-terminated payload string.
