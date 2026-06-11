# Research: sources/perfetto/include/perfetto/tracing/platform.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/platform.h`
- Purpose: embedder-facing abstraction for TLS, task runners, process/thread identity, and shutdown hooks.
- Important symbols: `PlatformThreadLocalObject`, `Platform`, `GetDefaultPlatform`, `SetCurrentProcessId`, `GetCurrentProcessId`, `GetOrCreateThreadLocalObject`, `CreateTaskRunner`, `GetCurrentProcessName`, `Shutdown`, `GetCurrentThreadId`.
- Dependencies/integration: `TracingMuxer` uses it for TLS and thread ids; initialization accepts a custom `Platform`.
- Risks/study notes: embedder owns TLS object lifetime and must destroy it at thread exit. `SetCurrentProcessId` is one-shot and must happen before tracing initialization.
