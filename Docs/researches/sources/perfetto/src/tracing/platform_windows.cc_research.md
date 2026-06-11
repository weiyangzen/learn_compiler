# Research: sources/perfetto/src/tracing/platform_windows.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/platform_windows.cc`
- Purpose: Windows `Platform` implementation with manual thread-exit cleanup for TLS.
- Important symbols: `PlatformWindows::instance`, `TlsAlloc/TlsFree`, `OnThreadExit()`, `GetOrCreateThreadLocalObject()`, `CreateTaskRunner()`, `GetCurrentProcessName()`, and the TLS callback machinery in `.CRT$XLP` plus `/INCLUDE` linker pragmas.
- Dependencies/integration: Win32 TLS APIs, `ThreadTaskRunner`, `TracingTLS`, and loader-invoked TLS callbacks.
- Risks/study notes: thread cleanup depends on module being implicitly loaded at process startup; comments explicitly say TLS callbacks are not invoked for `LoadLibrary()`-loaded modules.
