# Research: sources/perfetto/src/base/logging_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/logging_unittest.cc`
- Purpose: tests logging callback behavior, ring-buffer semantics, and crash-key serialization helpers.
- Important symbols: `g_last_line`, `LogRingBufferTest`, `CrashKeysTest`.
- Dependencies: `logging.h`, crash keys, `LogRingBuffer`, threading primitives for concurrent append test.
- Integration role: validates callback override, ring-buffer readback/truncation/wrapping, multi-thread writer tolerance, and crash-key set/clear/scoped behavior.
- Risks/coverage gaps: does not assert actual stderr formatting or Android/logcat paths.
- Study notes: concurrent ring-buffer test expects unordered presence of one line per thread, matching deliberately weak ordering guarantees.
