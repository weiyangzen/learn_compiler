# Research: sources/perfetto/test/stress_test/configs/xxl_packets.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/xxl_packets.cfg`
- Purpose: giant-packet scenario with discard-on-full buffers.
- Important configuration: `4` threads, `max_events: 5`, `nesting: 2`, `payload_mean: 8000000`, `payload_write_time_ms: 100`, buffer `fill_policy: DISCARD`.
- Dependencies/integration: explicitly tests behavior for very large nested packets under discard semantics.
- Risks/study notes: comments and config differ slightly (`32MB` comment vs nested 8MB halves yielding effectively 16MB per level), so comments should not be treated as authoritative.
