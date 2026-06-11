# Research: sources/perfetto/src/trace_processor/tp_metatrace.h

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tp_metatrace.h`
Purpose: declares the trace processor’s standalone metatracing subsystem. Important symbols: `Record` with timestamp/duration/event name plus NUL-delimited arg buffer, non-thread-safe `RingBuffer`, RAII `ScopedEvent`, `Enable`, `DisableAndReadBuffer`, and `PERFETTO_TP_TRACE` macro for scoped instrumentation. Dependencies: Perfetto base time/thread-checker/no-destructor utilities, public `MetatraceConfig`, and proto category enum headers. Integration role: gives TP internals a low-overhead way to emit scoped events without depending on the heavier base metatracing implementation. Risks/study notes: comments explicitly say the implementation is not thread-safe, `Record::AddArg` reallocates and leaks/reuses buffers per record lifetime, and `ScopedEvent` only finalizes if the record has not been overwritten, so high event rates can silently drop end-times.
