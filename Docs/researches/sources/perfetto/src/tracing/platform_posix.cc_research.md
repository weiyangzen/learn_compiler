# Research: sources/perfetto/src/tracing/platform_posix.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/platform_posix.cc`
- Purpose: POSIX-family `Platform` implementation with pthread TLS and thread-backed task runners.
- Important symbols: `PlatformPosix` singleton, `tls_key_`, custom TLS destructor workaround for re-entrant tracing teardown, `GetOrCreateThreadLocalObject()`, `CreateTaskRunner()`, `GetCurrentProcessName()`, and `Shutdown()` which deletes `this`.
- Dependencies/integration: uses `pthread_key_create/delete`, `ThreadTaskRunner`, `TracingTLS`, `/proc/self/cmdline` on Linux/Android, and `getprogname()` on Apple/FreeBSD.
- Risks/study notes: teardown semantics are subtle because TLS destruction can re-enter tracing; singleton persists after `GetDefaultPlatform()` and is not re-initializable post-shutdown.
