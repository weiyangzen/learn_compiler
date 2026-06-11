# Research: sources/perfetto/src/tracing/ipc/memfd.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/memfd.cc`
- Purpose: portable wrapper for detecting and invoking `memfd_create`.
- Important symbols:
  - `PERFETTO_MEMFD_ENABLED()` macro gates real implementation to Android/Linux-but-not-QNX.
  - `HasMemfdSupport()`: cached runtime check using `uname` kernel version guard and an actual `memfd_create` syscall probe.
  - `CreateMemfd(...)`: returns `ScopedFile` or sets `errno = ENOSYS`.
- Dependencies:
  - Raw syscalls, kernel-version parsing, `ScopedFile`, build flags.
- Integration role:
  - Used by `PosixSharedMemory::Create` and seal checking to decide whether sealed `memfd`-backed shared memory is available/safe.
- Risks:
  - Kernel-version guard exists because some old kernels reportedly segfault on `memfd_create` instead of returning `ENOSYS`; that historical workaround is important for robustness.
  - Syscall numbers are hard-coded for some architectures when sysroots lack definitions.
- Study notes:
  - This file is a compatibility layer, not a generic memory API. The interesting consumer is `posix_shared_memory.cc`.
