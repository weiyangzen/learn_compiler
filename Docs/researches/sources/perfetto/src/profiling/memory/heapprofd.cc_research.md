# Research: sources/perfetto/src/profiling/memory/heapprofd.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd.cc`
- Purpose: executable entrypoint for the heapprofd daemon, including crash-cleanup mode and central-daemon startup.
- Important symbols/config: `GetListeningSocket()` reads inherited socket FD from `kHeapprofdSocketEnvVar`; `StartCentralHeapprofd()` creates `HeapprofdProducer`, listens for clients, installs `SIGUSR1` handler to trigger `DumpAll()`, and also starts `JavaHprofProducer`.
- Dependencies: `EventFd`, `MaybeLockFreeTaskRunner`, `Watchdog`, `UnixSocket::Listen`, producer classes, tracing default socket, system properties reset helpers.
- Integration role: this file wires the native heap producer into the standalone daemon process model.
- Risks: `SIGUSR1` handler only notifies an `EventFd`, which is safe, but manual dump triggering is operationally subtle; startup assumes the listening socket is inherited from init/environment.
- Study notes: `--cleanup-after-crash` is a distinct mode that only resets heapprofd-related system properties and exits.
