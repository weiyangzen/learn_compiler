# Research: sources/perfetto/python/perfetto/trace_builder/proto_builder.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_builder/proto_builder.py`
Purpose: tiny Python-side trace construction helpers for Perfetto protobuf traces, with both in-memory and streaming modes.

Important symbols/configuration: `TraceProtoBuilder` owns a `Trace` proto and exposes `add_packet()` plus `serialize()`. `StreamingTraceProtoBuilder` takes `IO[bytes]`, creates standalone `TracePacket`s via `create_packet()`, then wraps each packet in a fresh `Trace` inside `write_packet()`.

Dependencies/integration: depends directly on generated `perfetto_trace_pb2.Trace` and `TracePacket`; this is a producer-side utility for tests, examples, or synthetic trace generation.

Risks/study notes: streaming output serializes one `Trace` message per packet, so readers must accept concatenated protobuf messages rather than one monolithic proto object. No flushing, validation, or type checks on the file-like sink.
