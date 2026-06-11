# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.cc`
- Purpose: parses Android input-event protos into typed Winscope tables plus generic args.
- Important symbols: `ParseAndroidInputEvent` probes a fixed field-order array and dispatches to `ParseMotionEvent`, `ParseKeyEvent`, or `ParseWindowDispatchEvent`; each parser inserts a row, stores raw proto as base64 string-pool entry, then expands proto fields via `ProtoToArgsParser`.
- Dependencies: Android input-event pbzero decoders, `ArgsTracker`, `ArgsParser`, `ClockTracker`, Winscope proto-name mapping, stats.
- Integration role: bridges trace packets into `android_motion_events`, `android_key_events`, and `android_input_event_dispatch` storage tables.
- Risks: only the first supported subfield is parsed; parse failures only increment stats and do not abort row insertion; raw-proto base64 storage is expensive but supports later inspection/search.
- Study notes: `TryConvertMonotonicTimestampFields` adds converted boottime values as args under `kernel_time`/`down_time` when `ClockTracker` can map monotonic timestamps.
