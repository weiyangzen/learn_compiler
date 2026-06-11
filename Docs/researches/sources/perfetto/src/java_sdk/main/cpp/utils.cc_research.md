# Research: sources/perfetto/src/java_sdk/main/cpp/utils.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/utils.cc`
Purpose: helper implementation for building and controlling `libperfetto_c` tracing sessions from C++. It serializes trace config protobufs through the C ABI and wraps asynchronous stop/flush APIs.

Important symbols: `TracingSession::Builder::Build`, `TracingSession::Adopt`, move constructor, destructor, `FlushBlocking`, `WaitForStopped`, `StopAsync`, `StopBlocking`, `ReadBlocking`. `Build()` constructs `perfetto_protos_TraceConfig` with one buffer and one datasource, optionally embedding `TrackEventConfig` enabled/disabled categories, then creates an in-process tracing session and starts it.

Dependencies: Perfetto public ABI headers (`heap_buffer.h`, `tracing_session_abi.h`, generated `.pzc.h` config schemas), plus `utils.h`. Integration role: reusable native support layer for the Java SDK sample. Risks/study notes: `FlushBlocking` captures `result` by reference from an async callback and assumes callback always fires before return; destructor force-stops active sessions, so ownership semantics are RAII-heavy.
