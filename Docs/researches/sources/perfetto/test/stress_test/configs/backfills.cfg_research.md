# Research: sources/perfetto/test/stress_test/configs/backfills.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/backfills.cfg`
- Purpose: high-backpressure stress scenario with one process and eight threads doing slow payload writes.
- Important configuration: `rate_mean: 100`, `payload_mean: 640`, `payload_write_time_ms: 100`, 10s trace, 500000 KB buffer.
- Dependencies/integration: feeds `StressTestConfig` and trace config for `perfetto.stress_test`.
- Risks/study notes: file is self-documented as currently failing with off-by-one `counter mismatch` errors across multiple sequences, so it appears to be a known regression reproducer more than a stable passing preset.
