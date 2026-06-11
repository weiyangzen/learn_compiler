# Research: sources/perfetto/src/trace_processor/importers/perf/mmap_record.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/mmap_record.h`
Purpose: declares common and MMAP2-specific record layouts for perf memory-mapping events. Important symbols: `CommonMmapRecordFields`, `BaseMmap2Record` with `BuildIdFields`/`InodeFields` union, `MmapRecord`, and `Mmap2Record`. Dependencies/integration: these types model the perf binary ABI and are later fed into mapping trackers. Risks/study notes: the union and static size assertion are ABI-sensitive; any kernel/userspace layout drift would break parsing.
