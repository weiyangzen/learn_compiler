# Research: sources/perfetto/src/base/utils.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/utils.cc`
- Purpose: cross-platform base utilities: page-size caching, allocator purge on Android, env var helpers, daemonization, executable path discovery, aligned allocation, MTE state query, and hex dumping.
- Important symbols/config: `internal::g_cached_page_size` and `GetSysPageSizeSlowpath()` cache page size; `CheckCpuOptimizations()` is a constructor-time x86 feature gate behind `PERFETTO_X64_CPU_OPT`; `Daemonize()` double-purposes a `Pipe` to synchronize parent/child detachment.
- Dependencies/integration: pulls in build flags, file/pipe/string helpers, `GetBootTimeNs/GetWallTimeNs`, OS APIs (`fork`, `setsid`, `readlink`, `_NSGetExecutablePath`, `GetModuleFileNameA`, `prctl`, `posix_memalign`, `_aligned_malloc`).
- Risks/study notes: several behaviors are platform-conditional and fail-hard via `PERFETTO_CHECK/FATAL`. Android allocator purge uses `dlsym(mallopt)` for SDK compatibility. CPU feature enforcement is ABI-relevant because unsupported CPUs exit at process startup.
