# Research: sources/perfetto/src/profiling/perf/unwind_queue_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/unwind_queue_unittest.cc`
Validates queue semantics in straight-line and wraparound cases. The tests show expected behavior for full-buffer detection, partial reads, modulo indexing, and reader catch-up. This is useful as executable documentation for the SPSC contract. It does not exercise concurrency or memory-order races, so confidence is limited to logical indexing behavior.
