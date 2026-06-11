# Research: sources/perfetto/test/stress_test/stress_test.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/stress_test.cc`
- Purpose: orchestrates end-to-end stress runs by starting `traced`, multiple `stress_producer` subprocesses, and the `perfetto` CLI, then parses the trace back to validate packet sequencing and payload integrity.
- Important symbols: `TestHarness`, `TestResult`, `ParsedTraceStats`, `ReadbackTrace`, `ParseTracePacket`, `CtrlCHandler`, `StressTestMain`. Validation checks per-sequence last-packet markers, LCG-generated `seq_value`, monotonic counters, nested payload symmetry/content, and thread counts.
- Dependencies/integration: consumes generated `kStressTestConfigs`, uses `base::Subprocess`, `protozero` low-level parsing, generated `TracePacket`/`TestEvent` decoders, and resource-usage accounting.
- Risks/study notes: results directory is deleted via shell `rm`/`rmdir`, subprocess health checks are time-based, and only the last producer’s `posix_rusage` is preserved. Parsing assumes trace packets are field `1` length-delimited in raw trace format, which is correct but intentionally low-level.
