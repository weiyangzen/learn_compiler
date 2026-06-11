# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/memory.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/memory.py`
- Purpose/integration: targeted validation for `linux.memory.process` and `linux.memory.high_watermark`, covering intervalized per-process RSS/swap state and RSS high-watermark tracking on a real Android trace.
- Risks/study notes: coverage is narrow but useful for schema expectations; outputs show many memory columns can remain `NULL`, so downstream consumers cannot assume full RSS decomposition is always present.
