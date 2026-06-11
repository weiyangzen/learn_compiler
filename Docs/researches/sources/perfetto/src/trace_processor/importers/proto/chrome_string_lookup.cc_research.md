# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_string_lookup.cc`
Builds friendly `StringId` lookups for Chrome process/thread enum values, preferring hand-authored readable labels and falling back to generated proto enum names. The constructor precomputes two maps over `ProcessType_MIN..MAX` and `ThreadType_MIN..MAX`; `GetProcessName`/`GetThreadName` return `kNullStringId` for unknown values and log debug messages. Dependencies are Chromium enum pbzero helpers and `TraceStorage`. Risk/study note: mapping quality depends on manual switch maintenance; newly added enums still work via generated names but lose readability until explicitly curated.
