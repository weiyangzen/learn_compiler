# Research: sources/perfetto/include/perfetto/public/abi/track_event_hl_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/track_event_hl_abi.h`
- Purpose: compact high-level ABI for emitting common track events without manual protobuf serialization.
- Key symbols: proto field tagged unions (`PerfettoTeHlProtoField*`), extra parameter tagged unions (`PerfettoTeHlExtra*`), nested track descriptors, single entrypoint `PerfettoTeHlEmitImpl`.
- Dependencies/integration: builds on track-event/data-source ABIs and expects null-terminated pointer arrays for variable-length argument lists.
- Risks/study notes: flexible but array-terminated API is error-prone in C; field/extra discriminators must match union arm exactly; interned-string support is partial and depends on `interned_type_id`.
