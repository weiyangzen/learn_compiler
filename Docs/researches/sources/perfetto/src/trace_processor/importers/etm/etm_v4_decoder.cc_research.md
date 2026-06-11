# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.cc`
Purpose: wraps OpenCSD packet processing into a simpler decode API with status handling and mapping lookup enrichment. `Init` wires logger, protocol config, instruction decode, memory access, and element callbacks; `TraceElemIn` decorates certain element kinds with `MappingVersion` context before forwarding to the delegate.
Integration: core ETM raw-stream decoder used by `ElementCursor`. Risks/study notes: instruction ranges that cross mapping boundaries only log an error and continue; size arguments are clamped to `uint32_t` because OpenCSD uses 32-bit lengths.
