# Research: sources/perfetto/src/profiling/perf/event_reader.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/event_reader.h`
- Purpose: declares the perf ring-buffer wrapper and per-CPU event reader abstraction.
- Important symbols/config: `PerfRingBuffer`, `EventReader`, `ConfigureEvents`, `ReadCounters`, `ReadUntilSample`, `EnableEvents`, `DisableEvents`, fixed `kMaxPerfRecordSize = 64k`.
- Dependencies/integration: uses `perf_event_mmap_page`, `base::ScopedFile`, `EventConfig`, and common perf sample types.
- Risks/study notes: `EventReader` is move-only and CPU-bound; ring buffer presence is the switch between sampling and polling modes.
