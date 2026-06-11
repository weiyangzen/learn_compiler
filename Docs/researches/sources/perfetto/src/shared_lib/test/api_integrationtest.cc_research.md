# Research: sources/perfetto/src/shared_lib/test/api_integrationtest.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/test/api_integrationtest.cc`
Purpose: comprehensive integration test suite for the shared-library C API, covering protobuf decoding, serialization helpers, data-source lifecycle, async stop/flush, TLS/incremental state, trigger activation, and track-event macros.

- Important symbols: global test data sources (`data_source_1`, `data_source_2`, `data_source_protovm`), `MockDs2Callbacks`, fixtures `SharedLibProtozeroSerializationTest`, `SharedLibDataSourceTest`, `SharedLibProducerTest`, `SharedLibTrackEventTest`, and numerous matcher-heavy tests.
- Dependencies: large public ABI surface (`producer`, `data_source`, `heap_buffer`, `pb_decoder`, `tracing_session`, `track_event`, generated `.pzc.h` schemas), shared-lib test utils, gtest/gmock, `reset_for_testing.h`.
- Integration role: executable end-to-end validation that the C ABI can serialize protos, register data sources, trace packets, manage async lifecycle, expose custom TLS/incremental state, emit ProtoVM metadata, activate triggers, and use both high-level and low-level track-event APIs.
- Risks: many tests encode assumptions about internal muxer timing and stop-state races, especially `GetInstanceLockedStopBeforeRelease` and incremental-state-clear tests gated by `PERFETTO_FLAGS_TRACK_EVENT_INCREMENTAL_STATE_CLEAR_NOT_DESTROY`. Failures may indicate either ABI regressions or internal scheduling changes.
- Study notes: this is the best visible map of the shlib API surface. It shows how generated C proto writers are used, how `PerfettoPbDecoder` is intended to be iterated, how category enablement is cached, and how track-event interned data is expected to appear on the wire.
