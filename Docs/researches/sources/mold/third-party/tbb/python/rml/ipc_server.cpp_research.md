# Research: sources/mold/third-party/tbb/python/rml/ipc_server.cpp

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/rml/ipc_server.cpp`
- Purpose: implements an RML server variant that coordinates TBB worker usage across processes via semaphores for the Python IPC mode.
- Important symbols/configuration: environment keys `IPC_ENABLE`, `MAX_THREADS`, `IPC_ACTIVE_SEMAPHORE`, `IPC_STOP_SEMAPHORE`; exported hooks `__RML_open_factory`, `__TBB_make_rml_server`, `set_active_sem_name`, `release_resources`, `release_semaphores`.
- Dependencies/integration role: depends heavily on TBB internals (`rml_tbb`, `thread_monitor`, `governor`, `scheduler_common`) plus POSIX semaphores/threads; creates `ipc_server`, `ipc_worker`, `ipc_waker`, and `ipc_stopper` state machines to gate worker activation.
- Risks/study notes: this is concurrency-critical code with many atomic transitions and manual lifetime rules; `mktemp` is explicitly used for semaphore names, library unloading is intentionally suppressed with a handle hack, and fork/atexit reinitialization paths are complex.
