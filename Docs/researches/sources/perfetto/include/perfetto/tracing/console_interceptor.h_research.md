# Research: sources/perfetto/include/perfetto/tracing/console_interceptor.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/console_interceptor.h`
Declares `ConsoleInterceptor`, an interceptor that decodes trace packets/track events and prints them to stdout/stderr, with TLS sequence tracking and optional ANSI colors. Important symbols are lifecycle overrides, `OnTracePacket`, testing hook `SetOutputFdForTesting`, TLS `ThreadLocalState`, and helpers for formatting/debug-annotation printing. Dependencies include interceptor/track-event state machinery, pbzero decoder forward declarations, platform fd headers, and logging/compiler helpers; integration role is debugging/inspection of live traces. Risks/study notes: it assumes one trace-writer sequence per thread in TLS and uses buffered writes for atomicity, so ordering/formatting behavior matters in multithreaded traces.
