# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.h`
- Purpose: declares the ViewCapture-specific args parser and its de-interning cache.
- Important symbols: `flat_key_to_iid_args`, `ERROR_MSG`, templated `DeinternString` helpers.
- Dependencies: base `ArgsParser`, winscope tables, trace-processor context.
- Integration role: parser-side utility consumed by `ViewCaptureParser`.
- Risks: `ERROR_MSG` is a runtime `StringView` member instead of static storage; otherwise the API is straightforward.
- Study notes: cache is keyed by interned flat-key `StringId`, not raw string, matching storage conventions.
