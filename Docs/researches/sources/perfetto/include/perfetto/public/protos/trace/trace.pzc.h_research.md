# Research: sources/perfetto/include/perfetto/public/protos/trace/trace.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/trace.pzc.h`
- Purpose: generated top-level `Trace` container schema.
- Key symbols: `perfetto_protos_Trace.packet` repeated message field of type `TracePacket`.
- Dependencies/integration: canonical top-level public trace wrapper around repeated packets.
- Risks/study notes: intentionally minimal; actual payload richness lives in `TracePacket`, not shown in this subset.
