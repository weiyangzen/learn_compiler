# Research: sources/perfetto/src/tracing/ipc/posix_shared_memory.h

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/posix_shared_memory.h`
- Purpose: declaration of the POSIX `SharedMemory` implementation and factory.
- Important symbols:
  - `PosixSharedMemory::Factory`
  - `Create(size_t)`
  - `AttachToFd(base::ScopedFile, bool require_seals_if_supported = true)`
  - Accessors `fd()`, `start()`, `size()`
- Dependencies:
  - `SharedMemory` interface, build flags, `ScopedFile`.
- Integration role:
  - This is the platform-specific shared-memory type used by producer IPC, service IPC, and tests on Unix-like platforms.
- Risks:
  - Header-level platform `#if` means callers must compile-conditionally include/use it.
- Study notes:
  - The API is small; most of the nuance is in attach-time seal checks and creation policy from the `.cc`.
