# Research: sources/perfetto/include/perfetto/public/thread_utils.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/thread_utils.h`
Portable inline `PerfettoGetThreadId()` wrapper selecting platform-specific implementations. It depends on `thread_utils_abi.h` for `PerfettoThreadId` and fallback implementation, plus per-OS headers (`gettid`, `syscall(__NR_gettid)`, `pthread_getthreadid_np`). Integration role is providing stable thread IDs for public C track UUID computation and tracing metadata. Risk is platform variance: the returned ID semantics come from the OS, and unsupported targets fall back to ABI-provided code whose behavior is not visible here.
