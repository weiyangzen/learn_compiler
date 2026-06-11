# Research: sources/perfetto/src/tracing/internal/interceptor_trace_writer_unittest.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/interceptor_trace_writer_unittest.cc`
Purpose: verifies callback arguments, auto-added trusted sequence ID, large-packet handling, mixed message/manual-stream usage, and flush callback ordering for interceptor writers.

Important symbols/config: `InterceptorTraceWriterTest`, mock callback plumbing through static function indirection, and tests around `TakeStreamWriter()` and `Flush()`. Dependencies are gtest/gmock plus the interceptor writer header.

Study notes: these tests clarify the interceptor writer contract: packets are delivered only on flush/new-packet boundaries, all packets from one writer share a sequence ID, and callback ordering is strict enough to compose with flush completions.
