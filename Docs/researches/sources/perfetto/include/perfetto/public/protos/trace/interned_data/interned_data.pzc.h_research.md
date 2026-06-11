# Research: sources/perfetto/include/perfetto/public/protos/trace/interned_data/interned_data.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/interned_data/interned_data.pzc.h`
- Purpose: generated schema for the `InternedData` packet payload and selected internable record types.
- Key symbols: `perfetto_protos_InternedData` with many repeated submessage fields (`event_categories`, `event_names`, `debug_annotation_names`, `source_locations`, V8 interned entities, GPU descriptors, strings, etc.); simple `AndroidJobName` message shown fully.
- Dependencies/integration: central to track-event low-level/high-level interning APIs and repeated emission of stable IDs instead of duplicated strings/messages.
- Risks/study notes: most referenced message types are only forward-declared in this file; understanding specific interning payloads requires their separate generated headers, not present here.
