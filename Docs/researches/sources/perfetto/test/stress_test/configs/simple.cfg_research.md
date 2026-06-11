# Research: sources/perfetto/test/stress_test/configs/simple.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/simple.cfg`
- Purpose: small deterministic baseline workload.
- Important configuration: single process/thread, `max_events: 1000`, `nesting: 8`, steady `500` events/s with `128`-byte payloads, 3s trace.
- Dependencies/integration: likely the easiest starter case for understanding producer/validator behavior.
- Risks/study notes: because `max_events` caps output, actual packet counts can stop before trace duration ends.
