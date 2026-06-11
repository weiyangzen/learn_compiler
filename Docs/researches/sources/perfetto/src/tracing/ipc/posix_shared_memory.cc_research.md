# Research: sources/perfetto/src/tracing/ipc/posix_shared_memory.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/posix_shared_memory.cc`
- Purpose: POSIX shared-memory implementation used by IPC tracing transports.
- Important symbols:
  - `PosixSharedMemory::Create(size)`: creates a sealed memfd when possible, otherwise falls back to an unlinked temp file in non-Android-tree builds; truncates to requested size and maps it.
  - `AttachToFd(fd, require_seals_if_supported)`: validates seals when required, stats the FD for size, and maps it.
  - `MapFD(...)`: `mmap`s the region as shared read/write and constructs the object.
  - Destructor: `munmap`.
  - `PosixSharedMemory::Factory::CreateSharedMemory`.
- Dependencies:
  - `mmap`, `ftruncate`, `fstat`, `fcntl` seals, temp-file utilities, memfd wrapper, `SharedMemory` interface.
- Integration role:
  - Backing store for IPC producer/service shared memory buffers on Unix-like platforms; can represent both locally created buffers and service-supplied FDs.
- Risks:
  - Seal policy differs between in-tree Android builds and out-of-tree builds; this is security-sensitive because unsealed FDs are more mutable.
  - `PERFETTO_CHECK` is used heavily for mmap/ftruncate/fstat success, so many failures are fatal rather than recoverable.
  - Fallback to temp files is disabled in Android in-tree builds.
- Study notes:
  - The key design point is “prefer sealed memfd, allow weaker fallback only in some builds.”
  - Pair with the unittest file to see expected lifetime and seal-validation behavior.
