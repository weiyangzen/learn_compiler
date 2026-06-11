# Research: sources/perfetto/src/profiling/memory/client_api_factory_standalone.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_factory_standalone.cc`
- Purpose: standalone/non-central factory that forks a private heapprofd child process and communicates with it over inherited socketpairs.
- Important symbols: `StartHeapprofdIfStatic` forks, daemonizes the child, starts `HeapprofdProducer` in `HeapprofdMode::kChild`, and installs a detached monitor thread in the parent; `ConstructClient` creates a per-session socketpair and sends the server end to the child over `g_client_sock`.
- Dependencies: `HeapprofdProducer`, `GetProducerSocket`, `UnixSocketRaw`, `MaybeLockFreeTaskRunner`, `Watchdog`, `GetCmdlineForPID`, environment variable `PERFETTO_HEAPPROFD_BLOCKING_INIT`.
- Integration role: supports environments where the profiled process runs its own private heapprofd rather than talking to the system daemon directly.
- Risks: daemonization plus manual FD cleanup are error-prone; detached monitor thread means lifecycle is intentionally loose; parent waits for the initial fork child before starting monitor flow.
- Study notes: the child’s `SetDataSourceCallback` sends a byte back to the parent so `MonitorFd` can trigger `AHeapProfile_initSession` for newly started sessions.
