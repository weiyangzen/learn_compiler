# Research: sources/perfetto/protos/perfetto/config/android/android_input_event_config.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_input_event_config.proto`
- Purpose: privacy-sensitive config schema for Android input-event tracing.
- Important symbols: `TraceMode`, `TraceLevel`, nested `TraceRule` with package/secure/IME matchers, and booleans for dispatcher input events, window dispatch, and evdev events.
- Integration role: policy layer deciding whether input events are omitted, redacted, or fully recorded.
- Risks: comments explicitly warn about severe privacy consequences, especially `TRACE_MODE_TRACE_ALL` and matcher misuse when events target multiple apps; only usable on debuggable builds.
- Study notes: rules are evaluated in order and the first match wins; package matcher semantics (`match_all` vs `match_any`) are easy to misread.
