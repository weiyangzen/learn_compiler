# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/struct.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/struct.h`
- Purpose: fixed-capacity heterogeneous record type.
- Important symbols: `Struct::kMaxFields = 8`, `fields` as `array<pair<string, Value>, 8>`, and `field_count`.
- Dependencies: `value.h`, STL array/utility/string.
- Integration role: compact named-field payload for intrinsics that need small structured returns/arguments.
- Risks/study notes: hard 8-field cap is silent in the type; overflow prevention must happen in callers.
