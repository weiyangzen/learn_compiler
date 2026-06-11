# Research: sources/perfetto/include/perfetto/public/abi/track_event_ll_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/track_event_ll_abi.h`
- Purpose: lower-level track-event ABI that exposes iteration over active track-event instances and interning utilities while leaving packet serialization to the caller.
- Key symbols: opaque per-instance TLS/incremental state types; `PerfettoTeLlImplIterator`; `Begin/Next/Break`; `DynCatEnabled`, `TrackSeen`, `Intern`.
- Dependencies/integration: thin specialization over generic data-source iteration plus track-event incremental state.
- Risks/study notes: manual iteration must always be completed or explicitly broken; low-level path trades code size for flexibility and exposes more room for caller protocol mistakes.
