# Research: sources/mold/third-party/zstd/tests/cli-tests/compression/multi-threaded.sh

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/compression/multi-threaded.sh`
Purpose: smoke test for multithread-related CLI switches. Key cases: `--single-thread`, `-T2`, `-T0`, `--auto-threads`, `--rsyncable`, and decompression warning scenarios. Dependencies: shell, `zstd`. Integration: exercises `nbWorkers` resolution and decompression MT warning path. Risks/study notes: does not assert exact worker counts; primarily catches crashes/regressions.
