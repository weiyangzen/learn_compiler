# Research: sources/perfetto/include/perfetto/tracing/tracing.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/tracing.h`
- Purpose: top-level public SDK entry point for initialization, session creation, startup tracing, triggers, and session control APIs.
- Important symbols: `TracingInitArgs`, `Tracing`, `TracingSession`, `StartupTracingSession`, `TracingError`, inline `Initialize()` and `NewTrace()`, backend factory slots, many async/blocking session methods.
- Dependencies/integration: selects built-in backends via inline factory wiring, exposes platform and buffer configuration knobs, and forwards to internal muxer/session implementations.
- Risks/study notes: inline backend selection is explicitly designed for link-time dead-code elimination. Initialization is effectively one-way until `Shutdown`/test reset. Several options are load-bearing for behavior and binary size, such as `enable_system_consumer`, clock overrides, and `track_event_buffer_exhausted_policy`.
