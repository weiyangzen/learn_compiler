# Research: sources/perfetto/src/trace_processor/importers/perf/perf_file.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_file.h`
Purpose: declares the on-disk `perf.data` file header and section descriptors. Important symbols: `PerfFile::Section`, `AttrsEntry`, and `Header`, including magic string and feature flag words. Dependencies/integration: `PerfDataTokenizer` and `AttrsSectionReader` treat these as the canonical file-layout contract. Risks/study notes: this is pure binary-layout code; it assumes direct struct reads are valid and does not encode endian conversion.
