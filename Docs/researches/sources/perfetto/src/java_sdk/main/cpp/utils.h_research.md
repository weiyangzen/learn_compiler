# Research: sources/perfetto/src/java_sdk/main/cpp/utils.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/utils.h`
Purpose: declarations for a simple synchronization primitive and RAII tracing-session wrapper around the C ABI. It is copied from shared-lib test utilities.

Important symbols: `WaitableEvent` with `Notify`, `WaitForNotification`, `IsNotified`; `TracingSession` and nested fluent `Builder`. Integration role: higher-level control plane used by `example.cc`. Risks/study notes: `TracingSession` is move-only and internally owns a raw `PerfettoTracingSessionImpl*`; there is no copy protection shown beyond lack of copy ctors, so callers must respect move semantics.
