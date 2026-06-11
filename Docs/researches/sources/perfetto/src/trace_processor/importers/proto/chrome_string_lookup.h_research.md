# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup.h`
Declares the lookup helper with constructor-time population and two query methods. Implementation stores `std::map<int32_t, StringId>` keyed by raw enum integers, not enum types, matching the `.cc` choice to avoid exhaustive-switch warnings. Integration role is a thin Chrome-specific naming service for parser code that wants user-facing labels. Minor note: headers include `optional`/`string_view` indirectly but this visible interface does not use them.
