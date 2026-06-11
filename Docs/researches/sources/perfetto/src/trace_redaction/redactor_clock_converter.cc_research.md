# Research: sources/perfetto/src/trace_redaction/redactor_clock_converter.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redactor_clock_converter.cc`
- Purpose: wraps trace processor clock synchronization for redaction-time timestamp normalization into the chosen trace clock domain.
- Key symbols: `RedactorClockSynchronizerListenerImpl` converts invalid snapshot events into hard failures but treats cache misses as OK; `RedactorClockConverter` defaults trace time state to boottime, lazily sets `primary_trace_clock_` in `GetTraceClock`, stores per-sequence default clocks, and exposes `AddClockSnapshot` / `ConvertToTrace`.
- Dependencies/integration: built on `trace_processor::ClockSynchronizer`, `TraceTimeState`, `ClockId`, and `BuiltinClock`; meant for transforms/builders that need timestamps aligned with `ProcessThreadTimeline`.
- Risks/study notes: only `kPerfDataSource` has a global default (`MONOTONIC_RAW`); unknown or unset datasource clocks are hard errors; conversion failure is surfaced as status rather than persisted diagnostics.
