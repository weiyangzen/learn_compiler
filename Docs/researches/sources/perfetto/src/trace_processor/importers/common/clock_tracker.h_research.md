# Research: sources/perfetto/src/trace_processor/importers/common/clock_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker.h`
Purpose: import-time clock conversion API and wrapper around `ClockSynchronizer`.

Important symbols/configuration:
- Hot-path inlined methods: `ToTraceTime` and `Convert`.
- `ToHostTraceTime` applies remote-machine offsets when the current machine is not default.
- Stores both private `sync_` and pointer `active_sync_` to support shared-primary fallback.
- Public low-level controls: `SetGlobalClock`, `SetTraceDefaultClock`, `AddDeferredIdentitySync`.

Dependencies/integration:
- Reads/writes `TraceProcessorContext::trace_time_state`.
- Listener class `ClockSynchronizerListenerImpl` implements `ClockSynchronizerListener`.

Risks/study notes:
- Performance-sensitive logic is inlined; correctness changes here affect parser hot paths.
- Comments are unusually useful: they explain the intended state machine for primary vs non-primary traces and deferred identity clocks.
- `num_conversions_` is part correctness instrumentation, not just metrics.
