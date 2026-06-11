# Research: sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc/chunk-8a95d8645f80-00001-of-00002_research.md` |
| 2 | 262144-333923 | `Docs/researches/chunks/sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc/chunk-8a95d8645f80-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8a95d8645f80-00001-of-00002`

## `sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc`

Purpose: this is a large GoogleTest/GMock unit test file for `TracingServiceImpl`, exercising service-level tracing behavior through mock producers/consumers, test shared memory, trace writers, file output, triggers, cloning, flushing, lifecycle events, filtering, stats, and shared-memory scraping. This chunk is only the first part of the file and ends mid-test in `StringFilteringSemanticTypeUnspecified`.

Important symbols/configuration:
- `TracingServiceImplTest`: base fixture that creates a `TracingServiceImpl` with `TestSharedMemory::Factory`, `TestTaskRunner`, injectable mock `Clock` and `Random`.
- `InitializeSvcWithOpts(...)`: recreates the service with custom `TracingService::InitOpts`, notably compressor injection.
- `MockClock`, `MockRandom`: dependency injection points used for deterministic timeout/probability tests.
- Helpers: `HasTriggerMode`, `HasLifecycleField`, `LowerCase`, `GetReceivedTriggers`, `GetForTestingStrings`, `ParseNotEmptyTraceFromFile`.
- Conditional zlib helpers under `PERFETTO_ZLIB`: `Decompress`, `DecompressTrace`, and tests for compressed IPC/file/clone paths.
- Constants mirror service limits: default/max shared-memory size, default page size, ProtoVM memory limit.
- The tests heavily use `TraceConfig` fields: buffers, data sources, producer/machine filters, trigger config, compression, `write_into_file`, output path/fd, flush modes, clone/transfer flags, UUIDs, trace filters, lifecycle/event observation, shared-memory sizing.

Dependencies:
- Core service API: `TracingService`, `TracingServiceImpl`, `Producer`, `Consumer`, `TraceWriter`, shared-memory ABI/arbiter.
- Test doubles: `MockProducer`, `MockConsumer`, `ProxyProducerEndpoint`, `TestSharedMemory`, `TestTaskRunner`.
- Generated protos: trace packets, trace config, trigger, trace UUID, trace stats, service events, provenance, test events, track-event descriptors.
- Proto filtering: `protozero::FilterBytecodeGenerator`, `ProtoDecoder`, pbzero packet constants.
- Platform/build gates: `PERFETTO_ZLIB`, `PERFETTO_OS_ANDROID`, `PERFETTO_DCHECK_IS_ON`, runtime `PERFETTO_FLAGS(BUFFER_CLONE_PRESERVE_READ_ITER)`.

Main behavior covered in this chunk:
- Session lifecycle: enable/disable, deferred start, timed sessions, one unique config at a time, consumer disconnect, producer reconnect.
- Trigger modes: `START_TRACING`, `STOP_TRACING`, `CLONE_SNAPSHOT`, timeout behavior, producer-name matching, max-per-24h limits, skip probability, repeated triggers, trigger packet emission.
- Producer/data-source matching: producer name filters, regex filters, dynamic `ChangeTraceConfig`, machine-name filters, host/default machine behavior, `trace_all_machines`.
- Flush mechanics: explicit flush, implicit flush on trace stop, batched flush IDs, periodic flush, no-flush data sources, write-to-file flush strategy, incremental-state clear scheduling.
- File output: `write_into_file`, output path/fd, max file size stop behavior, write period behavior, sync markers, filtering across write chunks.
- Compression: unsupported compression fallback plus zlib-backed compressed read/file/clone tests when enabled.
- Shared memory: config/hint/default sizing, producer-provided SMB validation, forbidden buffer commits, SMB scraping on flush/timeout/disable/disconnect, concurrent scraping TSAN coverage.
- Cloning: clone by ID/name, clone while stopped, clone permissions, clone disconnect/error paths, transfer-on-clone, clear-before-clone, clone lifecycle packets, clone trigger metadata, clone with file descriptor.
- Trace metadata/stats/events: UUID generation/config matching, trusted UID/PID/packet sequence IDs, trace writer stats histograms, service state queries, data-source updates, observable events, lifecycle event packets.
- Filtering: bytecode-based trace filtering, string filtering with regex/redaction policies; the chunk ends while setting up semantic-type filtering tests.

Integration role: this file is a regression and contract test suite for `TracingServiceImpl` as the central broker between consumers, producers, shared memory, trace buffers, file writers, filters, and generated trace metadata. It validates observable API behavior rather than internal implementation details, using mock endpoints and actual trace serialization/parsing to confirm service output.

Risks and fragility:
- Several tests depend on exact event ordering, checkpoint names, preamble packet counts, sequence IDs, or lifecycle packet timing.
- Time-based behavior is mostly controlled through `TestTaskRunner` and mock clock displacement, but timeout-related tests can still be sensitive to scheduling assumptions.
- Build-flag-specific paths mean coverage differs by platform/configuration.
- Some tests assert absence of mock calls via `OnConnect().Times(0)` after running idle; these are sensitive to mock behavior and service notification timing.
- File-output tests assume protobuf stream partitions and sync-marker placement remain stable.
- Shared-memory scraping tests manipulate low-level `SharedMemoryABI::Chunk` state directly; these are ABI-sensitive and tied to trace-writer internals.
- This is a partial chunk, so any helper/test definitions after `StringFilteringSemanticTypeUnspecified` are not visible here.

Study notes:
- Start with `TracingServiceImplTest` fixture to understand how service dependencies are injected and how mock producers/consumers are driven.
- `MockProducer::WaitFor...`, `ExpectFlush`, and `MockConsumer::ReadBuffers` are the dominant test control surface.
- Trigger behavior is best studied as a matrix: trigger mode, trigger timeout, stop delay, producer regex, rate limit, skip probability, and whether packets are emitted.
- Clone behavior is nuanced: cloned sessions may alter UUID MSB, apply filters, preserve copied buffers, optionally transfer/clear specific buffers, and emit lifecycle/trigger metadata only to cloned output.
- SMB scraping tests are important for ABI/binary-tooling relevance because they validate visibility of partially committed chunks and producer-provided shared memory ownership.

### Chunk 2: `chunk-8a95d8645f80-00002-of-00002`

## `sources/perfetto/src/tracing/service/tracing_service_impl_unittest.cc`

This chunk is a partial view of Perfetto tracing service unit tests. It exercises `TracingServiceImpl` behavior through `MockConsumer`, `MockProducer`, `TraceConfig`, trace writers, flush/disable flows, cloning, relay clock sync, named buffers, exclusive sessions, and ProtoVM state handling.

**Purpose**

The visible tests validate service-level tracing semantics rather than low-level packet encoding. Major areas covered:

- String filtering with semantic types, v2 bytecode, and `bytecode_overlay_v54`.
- Clone session behavior preserving filtered/redacted output.
- Races around final flush, disable, and consumer disconnection.
- Relay endpoint clock sync packet emission and disconnect behavior.
- Session semaphore admission control.
- Detach/attach lifecycle and detached timeout cleanup.
- Slow-starting data source and flush-timeout service events.
- Exclusive tracing session priority and abort behavior.
- Named buffer targeting by `target_buffer_name`.
- Trace provenance with `TRACE_BUFFER_V2`.
- ProtoVM patch application, incremental state serialization, routing, and clone behavior.
- Extension descriptor passthrough during service initialization.

**Important Symbols And Configuration**

Key test fixture/API symbols visible:

- `TEST_F(TracingServiceImplTest, ...)`: all tests use the same service fixture.
- `CreateMockConsumer()`, `CreateMockProducer()`: test harness endpoints.
- `consumer->Connect(svc.get())`, `producer->Connect(...)`: attach mocks to service.
- `TraceConfig`: central configuration object for buffers, data sources, triggers, semaphores, filters, exclusive priority, file writing, and ProtoVM.
- `TraceWriter`, `writer->NewTracePacket()`, `writer->Flush()`: packet production path.
- `consumer->EnableTracing()`, `DisableTracing()`, `FreeBuffers()`, `Flush()`, `ReadBuffers()`, `CloneSession()`, `Detach()`, `Attach()`.
- `producer->WaitForTracingSetup()`, `WaitForDataSourceSetup()`, `WaitForDataSourceStart()`, `WaitForDataSourceStop()`.
- `protozero::FilterBytecodeGenerator`: builds filtering bytecode and optional v54 overlay.
- `TraceConfig::TraceFilter::StringFilterChain::rules`: string redaction rules using regexes, atrace prefix matching, policies, and semantic types.
- `RelayEndpoint::SyncMode::{PING, UPDATE}`: remote clock sync state.
- `TraceConfig::BufferConfig::TRACE_BUFFER_V2`: used for provenance and ProtoVM tests.
- `VmProgram`, `VmCursorEnum::VM_CURSOR_DST`: ProtoVM program construction.

Notable config fields:

- `trace_filter.bytecode_v2`
- `trace_filter.bytecode_overlay_v54`
- `string_filter_chain.rules.policy`
- `rules.regex_pattern`
- `rules.semantic_type`
- `rules.atrace_payload_starts_with`
- `data_sources.config.name`
- `data_sources.config.target_buffer`
- `data_sources.config.target_buffer_name`
- `data_sources.config.protovm_config.memory_limit_kb`
- `buffers.size_kb`
- `buffers.name`
- `buffers.experimental_mode`
- `trigger_config.trigger_mode`
- `trigger_config.trigger_timeout_ms`
- `session_semaphores.name`
- `session_semaphores.max_other_session_count`
- `exclusive_prio`

**Dependencies**

The tests depend on:

- GoogleTest/GoogleMock matchers such as `EXPECT_THAT`, `Contains`, `Property`, `ElementsAre`, `UnorderedElementsAreArray`, `IsEmpty`, `HasSubstr`, `Eq`, `Not`.
- Perfetto generated protobuf types under `protos::gen` and pbzero field-number constants under `protos::pbzero`.
- Perfetto service interfaces: consumer, producer, relay endpoint, tracing service init options.
- Test task runner utilities: checkpoints, `RunUntilCheckpoint`, `RunUntilIdle`, `AdvanceTimeAndRunUntilIdle`, FD watches.
- Platform conditional `PERFETTO_BUILDFLAG(PERFETTO_OS_ANDROID)` and Android UIDs `AID_ROOT`, `AID_SHELL`.

**Integration Role**

This chunk acts as regression and integration coverage for service orchestration paths. It verifies that public-facing `TraceConfig` options are correctly interpreted by the tracing service and that emitted trace packets reflect the intended service behavior.

The string filtering tests are especially integration-heavy: they combine bytecode generation, semantic type propagation, regex redaction, atrace-specific filtering, producer packet writes, flushes, disabling, and buffer reads.

The ProtoVM tests validate interaction between producer-registered VM programs, buffer eviction, incremental state materialization, session cloning, and routing across multiple producers/data sources.

Named buffer tests cover config validation and mapping from user-visible buffer names to service-global buffer IDs.

**Risks And Edge Cases Covered**

Visible regression risks include:

- `bytecode_overlay_v54` ignored, losing semantic type information.
- `SEMANTIC_TYPE_UNSPECIFIED` matching incorrectly with v2 bytecode.
- Clone sessions returning unfiltered original packets instead of redacted packets.
- Consumer disconnect during final flush leaving invalid session state.
- Relay clock sync packets emitted after relay disconnect.
- Session semaphore count mismatches or limit violations.
- Detached tracing sessions leaking buffers after timeout.
- Slow data source start/flush diagnostics not emitted or not cleared.
- Exclusive sessions failing to block or abort lower-priority sessions.
- `target_buffer_name` not found, duplicate names, or mismatched index/name validation.
- ProtoVM incremental states not serialized after overwrites, not cloned, or routed to wrong VM.
- Extension descriptors not emitted with correct raw/gzip field selection.

**Study Notes**

- The tests repeatedly use a standard lifecycle: connect consumer/producer, register data source, configure `TraceConfig`, enable tracing, wait for setup/start, write packets, flush or disable, then inspect `ReadBuffers()`.
- `target_buffer` uses index-style config, but assertions check global buffer IDs, which appear one-based in these tests.
- `target_buffer=0` is treated as unset for backwards compatibility in mismatch testing.
- String filter redaction output uses placeholder-looking strings such as `P60R`, `P60RED`, and `P6`, so assertions encode exact expected redaction behavior.
- ProtoVM helper functions in this chunk are test-local utilities:
  - `WriteProtoVmPatches()` writes large patch packets to force buffer pressure.
  - `ExpectProtoVmPackets()` checks serialized VM state plus unapplied patch packets.
  - `CreateProtoVmProgram()` builds a simple VM program copying patch fields into incremental state fields.
- Several tests rely on timing simulation, especially slow-starting data sources, flush timeout diagnostics, and detached duration cleanup.
