# Research: sources/perfetto/protos/perfetto/trace/system_info/interrupt_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/system_info/interrupt_info.proto`
Purpose: captures IRQ ID-to-name mappings at trace start. Important symbols: `InterruptInfo`, nested `InterruptMapping` with `irq_id` and human-readable `name`. Integration role: `TracePacket.interrupt_info`, emitted by `linux.system_info` when configured. Risks/study: mapping is hardware-IRQ only and start-of-trace scoped; later IRQ renames or dynamic identities are not represented.
