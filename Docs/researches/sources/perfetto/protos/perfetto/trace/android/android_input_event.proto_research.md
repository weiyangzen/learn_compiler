# Research: sources/perfetto/protos/perfetto/trace/android/android_input_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/android_input_event.proto`
Purpose: detailed Android input tracing schema for motion, key, and dispatch-to-window events. Key symbols: `AndroidMotionEvent`, nested `Pointer`/`AxisValue`, `AndroidKeyEvent`, `AndroidWindowInputDispatchEvent`, wrapper `AndroidInputEvent` `oneof`; many fields use custom `typedef` annotations and `jstype = JS_STRING` for large ints. Dependencies: imports `typedef.proto`. Integration role: canonical structured input event payload for Winscope and trace packet ingestion, including redacted variants. Risks/study: timestamp meaning varies by wrapper event; redacted vs non-redacted branches are separate fields, and typed integer annotations are metadata only, not enum enforcement.
