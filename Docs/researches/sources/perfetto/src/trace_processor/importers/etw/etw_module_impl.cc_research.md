# Research: sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.cc`
Purpose: concrete ETW proto importer module that registers for `TracePacket::etw_events` and hands bundle payloads to `EtwTokenizer`. `TokenizePacket` slices the packet field and marks the field handled.
Integration: top-level ETW entry point inside trace packet tokenization. Risks/study notes: only one field is handled here; everything else is ignored by design.
