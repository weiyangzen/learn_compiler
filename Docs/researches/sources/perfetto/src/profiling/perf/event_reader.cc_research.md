# Research: sources/perfetto/src/profiling/perf/event_reader.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/event_reader.cc`
- Purpose: opens perf events, mmaps/reads kernel perf buffers, parses sample records, and exposes either polled counter snapshots or sampled `ParsedSample` objects.
- Important symbols/config: local `perf_event_open`, `PerfEventOpen`, `MaybeApplyTracepointFilter`, `PerfRingBuffer::{Allocate,ReadRecordNonconsuming,Consume}`, `EventReader::{ConfigureEvents,ReadCounters,ReadUntilSample,ParseSampleRecord,EnableEvents,DisableEvents}`.
- Dependencies/integration: depends on `perf_event_open`, `mmap`, `ioctl`, `event_config`, `regs_parsing`, and `CommonSampleData`; this is the kernel-facing ingestion layer for perf profiling.
- Risks/study notes: ring-buffer synchronization uses acquire/release semantics against kernel-owned `data_head/data_tail`; sample parsing supports only a specific subset of `sample_type` flags; comments note newer kernels may pad sample records, so parsing now allows trailing zero padding.
