# Research: sources/perfetto/src/tracing/test/api_integrationtest.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/perfetto/src/tracing/test/api_integrationtest.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/perfetto/src/tracing/test/api_integrationtest.cc/chunk-a45655fb5373-00001-of-00002_research.md` |
| 2 | 262144-297790 | `Docs/researches/chunks/sources/perfetto/src/tracing/test/api_integrationtest.cc/chunk-a45655fb5373-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a45655fb5373-00001-of-00002`

## `sources/perfetto/src/tracing/test/api_integrationtest.cc`

**Purpose:**  
Large Perfetto C++ integration test covering public tracing API behavior across backends. This chunk exercises track events, custom data sources, tracing sessions, incremental state, category filtering, descriptors, timestamps, counters, flushing, interceptors, observer callbacks, legacy trace-event macros, service state queries, and system-service reconnect behavior.

**Important symbols/configuration:**

- `PERFETTO_ENABLE_LEGACY_TRACE_EVENTS 1`: enables coverage for Chromium-style legacy trace macros.
- `PERFETTO_DEFINE_TEST_CATEGORY_PREFIXES("dynamic")`: marks categories starting with `dynamic` for runtime lookup.
- `PERFETTO_DEFINE_CATEGORIES(...)`: declares test categories, tags, groups, disabled-by-default category, and descriptors.
- `PERFETTO_TRACK_EVENT_STATIC_STORAGE()` and namespace variant: static storage for default and `other_ns` track-event registries.
- `PerfettoApiTest`: parameterized `gtest` fixture over `perfetto::BackendType`.
- `MockDataSource`, `CustomDataSource`, `MockDataSource2`: test data-source implementations.
- `MockTracingMuxer`: internal muxer stub used to inspect data-source registration and params.
- `TestIncrementalDataSource`, `TestClearSuccessDataSource`, `TestClearFailureDataSource`: incremental-state lifecycle and clear-behavior coverage.
- `ParsedIncrementalState`, `ReadSlicesFromTrace`: helper readback layer that reconstructs interned categories, event names, debug annotation names, and track ordering from parsed trace packets.
- `TestInterceptor`: validates trace packet interception, per-thread interceptor state, packet stitching, and lifecycle callbacks.
- `TrackEventSessionObserver` local test classes: validate observer start/stop/setup/incremental-state notifications.

**Dependencies visible in chunk:**

- Public Perfetto tracing API: `perfetto/tracing.h`, `perfetto::Tracing`, `TracingSession`, `DataSource`, `TrackEvent`, `Track`, `NamedTrack`, `CounterTrack`, `Flow`, `TerminatingFlow`.
- Test-only support: `test/gtest_and_gmock.h`, `test/integrationtest_initializer.h`, `src/tracing/test/api_test_support.h`, `src/tracing/test/tracing_module.h`.
- Generated proto APIs:
  - `.pbzero.h` for writing trace packets and typed fields.
  - `.gen.h` for parsing and asserting trace contents.
- Platform dependencies:
  - Windows: `<windows.h>`.
  - POSIX: sockets headers, `fcntl`, `lseek`, `close`, `remove`.
- C++ runtime: threads, atomics, condition variables, maps/sets, unordered containers, streams.

**Integration role:**  
This file is a high-level compatibility and regression suite for the tracing SDK/API surface. It deliberately avoids most non-public Perfetto headers except approved test support, so it catches accidental public-header dependencies. The tests validate both in-process and system backends through `TestWithParam<BackendType>`, using real sessions and parsed trace bytes rather than only mocks.

**Major behavior covered in this chunk:**

- Session lifecycle:
  - start/stop, blocking/nonblocking stop, repeated start/stop, empty sessions, unsupported backends, forbidden consumers, error callbacks.
- Trace configuration:
  - changing trace config during a session.
  - category enable/disable rules, tags, patterns, disabled-by-default categories, dynamic category prefixes.
  - timestamp unit multipliers and incremental vs absolute timestamp modes.
- Track events:
  - scoped, begin/end, instant, custom tracks, named tracks, pointer-derived tracks, global track `0`.
  - process/thread/custom track descriptors and descriptor ordering before events.
  - dynamic event names, static strings, filtered dynamic names.
  - typed args, inline typed proto fields, extension fields, debug annotations, raw annotations, custom annotations.
- Interning:
  - event names, categories, debug annotation names, source locations, log message bodies.
  - value-based, hash-based, and complex tuple-based interned data.
- Incremental state:
  - custom incremental state construction/destruction.
  - periodic clear behavior.
  - trait-based clear-in-place vs destroy/recreate behavior.
  - shared track-event incremental state across modules.
- Legacy macros:
  - legacy event phases, async/nestable async ids, flows, counters, metadata, dynamic string copy semantics, category group enabled state.
- Data sources:
  - registration/update, multiple registrations, no-flush flag inference, custom flush handling, async flush/stop, reentrant tracing guard.
- Interceptors/console:
  - custom interceptor lifecycle and packet decoding.
  - console interceptor output verification against golden lines.
- Counters:
  - counter track descriptors, units, categories, custom timestamps, delta encoding for incremental counters.
- System backend:
  - service restart/disconnect handling, async stop during disconnect, reconnect and new-session tracing.

**Risks and sharp edges:**

- Many tests depend on asynchronous ordering and explicit synchronization via `WaitableTestEvent`, `SyncProducers`, `Flush`, and blocking APIs. Small lifecycle changes can create flakes.
- Several tests inspect raw serialized trace contents using string search, which is convenient but less structurally robust than proto parsing.
- Tests use global/static state:
  - `PerfettoApiTest::instance`
  - `g_test_tracing_policy`
  - `TestIncrementalState::{constructed,destroyed}`
  - `TestInterceptor::instance`
  These require careful cleanup through `ResetForTesting()` and TLS-state clearing.
- Some behavior is platform-conditional or skipped, especially Windows system-backend file output and system-service disconnect tests.
- Disabled tests document known leaks/deadlock/UAF regression contexts; they are intentionally not active.
- `WaitableTestEvent::Wait()` has no timeout by design because of TSAN concerns, so a regression can hang the test process.
- The chunk ends mid-`CloneSession`; no notes should assume behavior beyond the visible start of that test.

**Study notes:**

- `ReadSlicesFromTrace` is the central helper for understanding expected trace semantics. It converts parsed packets into compact strings like `B:foo.Event(arg=(string)value)` and tracks interned state resets.
- Category tests are especially useful for learning Perfetto’s category matching precedence: explicit category, wildcard, tags, disabled tags/categories, category groups, and dynamic categories.
- Descriptor tests show the contract that track descriptors must be emitted before events on that track.
- Incremental timestamp tests distinguish packet timestamp clock defaults from explicit `timestamp_clock_id`.
- Legacy trace tests document compatibility behavior, including pointer-based string interning assumptions unless `_COPY` macros are used.
- The data-source tests demonstrate correct use of `TraceContext::NewTracePacket()`, `Finalize()`, `Flush()`, `GetDataSourceLocked()`, async stop, and async flush.

### Chunk 2: `chunk-a45655fb5373-00002-of-00002`

## `sources/perfetto/src/tracing/test/api_integrationtest.cc`

This chunk contains integration tests for Perfetto’s public tracing API, focused on startup tracing, concurrent sessions, initialization behavior, async socket creation, and test-suite lifecycle shutdown.

Important symbols and fixtures:
- `PerfettoStartupTracingApiTest`: parameterized over backend type, but instantiated only with `perfetto::kSystemBackend`. It wraps `SetupStartupTracingBlocking`, stores a `std::unique_ptr<perfetto::StartupTracingSession>`, and aborts/syncs producers during teardown.
- `ConcurrentSessionTest`: starts a real `perfetto::test::SystemService`, initializes Perfetto with in-process and system backends, and validates concurrent session behavior.
- `PerfettoApiInitTest`: tests API calls before initialization, policy-controlled consumer setup, split initialization, and async socket flows.
- `BackendTypeAsString`: maps `perfetto::BackendType` test params to readable gtest suffixes.
- `PerfettoApiEnvironment`: global environment checking `Tracing::Shutdown()` behavior after all tests.

Key configuration patterns:
- Trace configs generally allocate a 1024 KB buffer and enable `track_event`.
- Startup tracing configs set `duration_ms(500)`, disable all categories, then enable `"test"` or selected categories.
- Compatibility is tested by varying serialized `TrackEventConfig`, including category order and `filter_debug_annotations`.
- `supports_multiple_data_source_instances = false` is used to verify rejection/non-start of a second concurrent data source instance.
- `enable_system_consumer = false` tests deferred creation of the system consumer backend.

Dependencies visible in the chunk:
- Perfetto public APIs: `perfetto::Tracing`, `TracingSession`, `StartupTracingSession`, `TrackEvent`, `TraceConfig`, `TracingInitArgs`.
- Perfetto test utilities: `SystemService`, `SyncProducers`, `DisableReconnectLimit`, `TracingMuxerImplInternalsForTest`.
- Trace-event macros: `TRACE_EVENT_BEGIN`, `TRACE_EVENT_END`, `TRACE_EVENT_INSTANT`, `TRACE_EVENT_CATEGORY_ENABLED`.
- GTest/GMock matchers and mocks: `TEST_P`, `TEST_F`, `TEST`, `EXPECT_THAT`, `ElementsAre`, `Contains`, `Property`, `testing::MockFunction`.
- Unix socket APIs under `!PERFETTO_OS_WIN`: `socket`, `sockaddr_un`, `connect`.

Integration role:
- These tests validate that startup tracing buffers events before a normal trace session starts, then adopts compatible startup data into the main trace.
- They exercise system backend behavior including producer reconnection, producer-provided shared memory buffers, async socket establishment, and system service restarts.
- They verify that public tracing APIs are safe when Perfetto is not initialized.
- The final static member declarations/definitions register data source static storage required by the custom test data sources used throughout the file.

Risks and edge cases:
- Teardown explicitly calls `SyncProducers()` after startup tracing because producer reconnection may still be in flight; resetting too early can crash by deleting a producer referenced by transport reconnection.
- Several startup tracing tests are disabled with TODOs referencing flaky/failing behavior around drop policy, abort callbacks, and never-started main tracing.
- Async socket tests use a global heap-allocated `CreateSocketFunction*`; cleanup depends on `ResetCreateSocketFunction()`, and callbacks must be completed in the expected order.
- `ConnectUnixSocket()` does not check socket/connect errors in this chunk, so failures would surface indirectly.
- Concurrent-session tests intentionally read traces where incremental state may not be cleared if the second session never really started.

Study notes:
- Startup tracing adoption is compatibility-based, not byte-for-byte config equality; category order can differ, but privacy-affecting config changes prevent adoption.
- Events emitted before `SetupStartupTracing()` are intentionally not retained.
- Startup tracing can include multiple data sources, but only contributing sources produce startup packets.
- In-process backend is excluded from startup tracing instantiation.
- `Tracing::Initialize()` can be called in stages: first for in-process, later for system backend, while preserving registered data sources.
- Async system backend setup supports delayed socket creation and reconnection after service restart.
