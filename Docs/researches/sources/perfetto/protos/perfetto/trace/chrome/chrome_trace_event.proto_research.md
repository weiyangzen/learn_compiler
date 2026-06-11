# Research: sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_event.proto`
Purpose: legacy Chrome trace-event transport plus metadata/string tables/JSON subtraces. Key symbols: recursive `ChromeTracedValue`, `ChromeTraceEvent` and `Arg`, `ChromeEventBundle`, `ChromeLegacyJsonTrace`, `ChromeMetadata`, `ChromeStringTableEntry`. Dependencies: self-contained. Integration role: backward-compat path for Chrome tracing while TrackEvent becomes preferred. Risks/study: many parts are explicitly deprecated; `ChromeTracedValue` is flexible but more complex to decode than typed event protos.
