# Research: sources/perfetto/test/stress_test/configs/stalls.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/stalls.cfg`
- Purpose: high-volume large-payload case aimed at stall behavior.
- Important configuration: `8` processes, `4` threads each, `max_events: 10000`, `1000` events/s, `10000`-byte payloads, huge `500000 KB` buffer.
- Dependencies/integration: pairs well with the producer’s `kStall` buffer exhausted policy.
- Risks/study notes: comments estimate 10 MB/s per thread; this preset is likely meant to drive blocking/backpressure rather than discard behavior.
