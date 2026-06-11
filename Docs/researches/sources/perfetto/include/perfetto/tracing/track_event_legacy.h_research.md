# Research: sources/perfetto/include/perfetto/tracing/track_event_legacy.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event_legacy.h`
Purpose: compatibility shim mapping legacy Chrome/V8 trace-event macros onto Perfetto track events.

- Disabled by default unless `PERFETTO_ENABLE_LEGACY_TRACE_EVENTS` is set to `1`.
- Declares `legacy::ConvertThreadId<T>` customization point plus specialization for `PerfettoLegacyCurrentThreadId`.
- Internal macros route phases, flags, thread IDs, IDs, timestamps, and scopes onto Perfetto tracks using `PERFETTO_INTERNAL_TRACK_EVENT_WITH_METHOD`.
- Exposes a large subset of legacy macros: scoped events, instant events, counters, async/nestable async events, metadata, clock sync, object lifecycle, and category-enabled helpers.
- Integration role: preserves old instrumentation call sites while emitting modern Perfetto track events.
- Dependencies are `track_event.h` plus many internal legacy helpers defined elsewhere.
- Risks/study notes: this file is macro-heavy and sensitive to flag semantics; several behaviors are emulated by choosing tracks rather than reproducing legacy fields exactly; dynamic-string “COPY” forms allocate/copy and are costlier than static-name paths.
