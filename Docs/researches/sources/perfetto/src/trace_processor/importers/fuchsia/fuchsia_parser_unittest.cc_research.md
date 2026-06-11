# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_parser_unittest.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_parser_unittest.cc`
- Purpose: unit tests for Fuchsia trace tokenization/parsing, including raw FXT event decoding, embedded Perfetto proto blobs, and scheduler state/waker handling.
- Important symbols: extensive `TraceProcessorContext` test harness setup with mocks for sched/event/process trackers; `Tokenize()` serializes `trace_bytes_` into a `TraceBlobView` and feeds `FuchsiaTraceTokenizer`; tests cover corrupted traces, inline instant events, boolean args, embedded proto packets, scheduler wake/switch records, and waker attribution into `thread_state_table`.
- Dependencies/integration: validates interaction among tokenizer, sorter, parser, clock tracker, storage tables, and mocked trackers. The `FxtWithProtos` case is especially important because it shows Fuchsia import can encapsulate Perfetto `TracePacket`s and rely on shared proto importer infrastructure.
- Risks/study notes: tests assert stats remain zero for many happy paths, so these counters are part of the intended contract. This file is also the best visible spec for expected scheduler semantics like `waker_utid`/`waker_id`.
