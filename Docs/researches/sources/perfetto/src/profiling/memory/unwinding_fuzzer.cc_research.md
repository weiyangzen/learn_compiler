# Research: sources/perfetto/src/profiling/memory/unwinding_fuzzer.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unwinding_fuzzer.cc`
- Purpose: fuzzes wire-message parsing and unwind handling by feeding arbitrary bytes into `UnwindingWorker::HandleBuffer`.
- Important symbols/config: `NopDelegate`, `FuzzUnwinding`, `UnwindingMetadata` opened on `/proc/self/maps` and `/proc/self/mem`.
- Dependencies/integration: uses real process memory/maps with dummy delegate and empty socket/shmem state.
- Risks/study notes: because arbitrary input is treated as a wire buffer, this is mainly a parser/unwinder hardening harness rather than a realistic protocol-flow test.
