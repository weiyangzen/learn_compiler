# Research: sources/perfetto/test/stress_test/configs/bursts.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/bursts.cfg`
- Purpose: bursty multi-process workload to test transient producer spikes.
- Important configuration: `num_processes: 10`, one thread each, steady 10 events/s then 250ms bursts every 2s at 1000 events/s with 512-byte payloads; 20 MB trace buffer.
- Dependencies/integration: used by the generated config blob set and interpreted by `stress_producer`.
- Risks/study notes: comments estimate aggregate bandwidth (~50 MB/s), so this preset is intended to exercise buffering/throughput rather than deep nesting or huge packets.
