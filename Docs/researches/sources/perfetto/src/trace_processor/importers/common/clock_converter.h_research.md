# Research: sources/perfetto/src/trace_processor/importers/common/clock_converter.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/clock_converter.h`
Purpose: public API for converting trace time to wall-clock or monotonic values after parsing.

Important symbols/configuration:
- Convenience wrappers: `ToAbsTime`, `ToRealtime`, `ToMonotonic`.
- Hardcodes supported target clocks to REALTIME and MONOTONIC.
- Stores lazily-populated `timelines_` keyed by `ClockId`.

Dependencies/integration:
- Requires `TraceProcessorContext` and previously-populated clock snapshot rows.
- Separate from `ClockTracker`: this is a post-hoc query helper, not live import-time conversion logic.

Risks/study notes:
- API errors when the requested target clock never appeared in the trace.
- Comments make memory-usage intent explicit: only selected clocks are materialized.
