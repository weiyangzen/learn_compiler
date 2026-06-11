# Research: sources/perfetto/include/perfetto/tracing/track_event_interned_data_index.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event_interned_data_index.h`
Purpose: templated infrastructure for custom interned-data dictionaries used by track events.

- Trait families:
  - `BigInternedDataTraits`: `unordered_map` keyed by full value.
  - `SmallInternedDataTraits`: `map` keyed by full value.
  - `HashedInternedDataTraits`: stores only hash keys, trading memory for collision risk.
- `TrackEventInternedDataIndex<InternedDataType, FieldNumber, ValueType, Traits>` derives from `BaseTrackEventInternedDataIndex`.
- Main API is `Get(...)`, which looks up or inserts an IID and serializes new interned data through `InternedDataType::Add(...)`.
- `GetOrCreateIndexForField` binds a field number to one index inside `TrackEventIncrementalState`, with DCHECK-only type/function-pointer consistency checks.
- Integration role: bridge between event-writing code and `interned_data.proto` fields.
- Risks/study notes: hashed traits explicitly assume no collisions; anonymous-namespace or duplicated index definitions can trip the corruption guard; there is a fixed-size interned-data index table and exhaustion ends in `PERFETTO_CHECK(false)`.
