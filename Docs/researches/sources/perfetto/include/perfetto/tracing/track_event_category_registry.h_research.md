# Research: sources/perfetto/include/perfetto/tracing/track_event_category_registry.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event_category_registry.h`
Purpose: compile-time and runtime registry for trace event categories.

- `Category` stores name, optional description, up to four tags, and compile-time parsed group-member lengths.
- Important APIs: `SetDescription`, `SetTags`, `Group`, `FromDynamicCategory`, `IsGroup`, `ForEachGroupMember`.
- `DynamicCategory` is the explicit wrapper for runtime category names, forcing users to opt into more expensive dynamic behavior.
- Internal helpers implement prefix matching for test categories and constexpr string/group validation.
- `internal::TrackEventCategoryRegistry` stores category array plus per-category `std::atomic<uint8_t>` enable state, and exposes category lookup, validation, and per-instance enable/disable hooks.
- Integration role: macro expansion in `track_event.h` depends on constexpr `Find()` to turn category literals into registry indices at compile time.
- Risks/study notes: invalid category names intentionally collapse to `nullptr` until later static-check failure; category groups are capped at four entries; state storage assumes enough bits for `kMaxDataSourceInstances`.
