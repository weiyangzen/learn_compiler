# Research: sources/perfetto/src/trace_processor/tp_metatrace.cc

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tp_metatrace.cc`
Purpose: implements trace processor self-instrumentation enable/disable and ring-buffer reading behavior. Important symbols: `MetatraceCategoriesToProtoEnum`, thread-local `g_enabled_categories`, `Enable`, `DisableAndReadBuffer`, `RingBuffer::Resize`, and `RingBuffer::ReadAll`. Dependencies: relies on types and declarations from `tp_metatrace.h` plus proto enum definitions. Integration role: runtime support for collecting internal TP events into a per-thread ring buffer and exporting them after execution. Risks/study notes: category conversion intentionally ORs multiple bits; `ReadAll` mutates `write_idx_` to prevent overwrite during callbacks, so reentrancy assumptions are subtle; unfinished records (`duration_ns == 0`) are silently dropped.
