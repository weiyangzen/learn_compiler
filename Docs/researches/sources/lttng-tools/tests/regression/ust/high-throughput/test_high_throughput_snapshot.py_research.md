# Research: sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput_snapshot.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput_snapshot.py`
- Purpose: validates snapshot-mode discarded-event accounting, especially that the terminal packet carries the same `events_discarded` value as the last regular packet.
- Important symbols: runs one normal app and one app that emits oversized events, snapshots twice, compares discarded counts, then reads packet headers directly from the per-CPU channel file using fixed x86_64 CTF1 offsets.
- Dependencies/integration: uses `bt2`, `taskset`, direct file I/O into trace stream files, and page size from `getconf PAGE_SIZE`.
- Risks/study notes: this is architecture- and layout-sensitive by design: it only runs on 64-bit x86_64 and hardcodes offset `72`. It is more of an ABI/layout regression than a generic functional test.
