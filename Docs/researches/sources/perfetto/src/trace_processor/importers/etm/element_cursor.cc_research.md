# Research: sources/perfetto/src/trace_processor/importers/etm/element_cursor.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/element_cursor.cc`
Purpose: cursor-like wrapper over ETM chunk decoding that filters OpenCSD trace elements one-at-a-time. `Filter` initializes decoder state from chunk/session metadata; `Next` drives decode/flush cycles; `TraceElemIn` stops on the next matching element.
Integration: SQL-facing or analysis-facing iteration helper layered over `EtmV4Decoder`, `StorageHandle`, and `TargetMemoryReader`. Risks/study notes: `GetInstructionRange` only exposes backing bytes when the resolved `MappingVersion` fully contains the decoded range; this file assumes `TraceElemIn`/decoder sequencing is correct and uses `PERFETTO_CHECK` on mapping presence for instruction ranges.
