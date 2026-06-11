# Research: sources/perfetto/src/shared_lib/data_source.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/data_source.cc`
Purpose: C ABI bridge for registering and driving shared-library data sources on top of Perfetto’s C++ tracing internals.

- Important symbols: opaque `PerfettoDsImpl`, async stop helper `PerfettoDsAsyncStopper`, `ShlibDataSource`, TLS helpers (`CreateShlibTls`, `CreateShlibIncrementalState`, `ClearShlibIncrementalState`), exported `PerfettoDs*` functions, thread-local `g_tls_cache`.
- Dependencies: public ABI headers (`data_source_abi.h`, `stream_writer_abi.h`, atomic ABI), protozero stream writer, tracing internals (`DataSourceType`, `TracingTLS`, `TracingMuxer`), `reset_for_testing.h`, `src/shared_lib/stream_writer.h`.
- Integration role: owns registration-time callback wiring, instance lifecycle forwarding, TLS/incremental-state construction, enabled-instance bookkeeping, trace iteration fast path, packet begin/end, and flush/stop async completion.
- Risks: lifetime and locking are subtle. `PerfettoDsImplGetInstanceLocked`/`ReleaseInstanceLocked` depend on internal-state lock discipline even across stop races. `enabled` is shared via atomic pointer to C callers; consistency depends on `enabled_instances` bitset + mutex. Data sources cannot be unregistered normally, so destruction is test-only. Callback combinations determine whether incremental state is created/cleared.
- Study notes: `PerfettoDsImplRegister` transfers ownership of `ds_impl` only on success. Trace iteration uses cached TLS per data source index and explicit `TracePrologue`/`TraceEpilogue`, which is the core fast-path mechanism exposed to macros.
