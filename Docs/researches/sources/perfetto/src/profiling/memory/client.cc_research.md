# Research: sources/perfetto/src/profiling/memory/client.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client.cc`
- Purpose: implements the in-process heapprofd client that handshakes with the daemon, captures stack/register context on sampled allocations, and writes malloc/free records into shared memory.
- Important symbols/config: `GetMaxTries` derives retry count from `block_client` and `block_client_timeout_us`; `CreateAndHandshake` transfers `/proc/self/maps` and `/proc/self/mem` FDs, receives `ClientConfiguration` plus shared-memory FD, then switches the control socket to nonblocking; `RecordMalloc` packages `AllocMetadata` and stack payload; `RecordFree` writes `FreeEntry`.
- Dependencies: Linux syscalls (`prctl`, `sigaltstack`, `clock_gettime`, `/proc/self/maps` parsing), `unwindstack` register capture, `SharedRingBuffer`, `wire_protocol.h`, `UnixSocketRaw`, `base::GetThreadId`.
- Integration role: this is the hot-path library component used by malloc hooks or custom heaps. It is the sole producer of wire-format records consumed by unwinding workers and later `HeapTracker`.
- Risks: code runs under malloc/free interception constraints and avoids heap use; stack-bound discovery is architecture- and libc-sensitive; post-fork/vfork detection is heuristic for `clone`/`vfork`; ring-buffer backpressure can force disconnect/error state.
- Study notes: main-thread stack bounds are cached from `/proc/self/maps` because `pthread_getattr_np` can allocate on bionic main thread; RISC-V gets special stack-pointer extraction logic because frame-pointer semantics are unreliable.
