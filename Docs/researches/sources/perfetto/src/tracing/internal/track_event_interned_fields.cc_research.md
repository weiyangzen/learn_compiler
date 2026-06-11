# Research: sources/perfetto/src/tracing/internal/track_event_interned_fields.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/internal/track_event_interned_fields.cc`
- Purpose: concrete `Add(...)` implementations for track-event interning tables.
- Important symbols:
  - `InternedEventCategory::Add`
  - `InternedEventName::Add`
  - `InternedDebugAnnotationName::Add`
  - `InternedDebugAnnotationValueTypeName::Add`
- Dependencies:
  - `protos::pbzero::InternedData` submessages; each method appends the appropriate interned-data entry and sets `iid` plus string payload.
- Integration role:
  - Used by `track_event_internal.cc` and related event-writing paths to populate intern tables instead of repeating strings per event packet.
- Risks:
  - Minimal logic here; correctness depends on stable IID allocation in surrounding code rather than this file itself.
- Study notes:
  - This file is intentionally thin; the interesting behavior lives in the templates/helpers declared in the corresponding header and the call sites in track-event writing.
