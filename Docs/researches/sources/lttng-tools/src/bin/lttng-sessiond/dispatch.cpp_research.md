# Research: sources/lttng-tools/src/bin/lttng-sessiond/dispatch.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/dispatch.cpp`
- Purpose: implements the UST registration dispatch thread, which assembles app command/notify socket pairs, publishes apps, and synchronizes them with existing sessions.
- Important symbols: `update_ust_app()` snapshots sessions under the session-list lock then synchronizes per session without holding the list lock; `sanitize_wait_queue()` removes apps whose notify socket never arrived before disconnect; `thread_dispatch_ust_registration()` is the main futex-driven worker; `send_socket_to_thread()` forwards app sockets to other threads via pipes.
- Dependencies: session list locking/ref APIs, UST app management, URCU queues/lists, `lttng_thread`, fd-limit accounting, health/testpoint instrumentation, and the `ust_domain_orchestrator`.
- Integration role: central concurrency bridge between registration threads that accept raw sockets and the rest of sessiond that needs fully-published/synchronized UST apps.
- Risks: correctness depends on publication order comments being honored; mixed raw allocation/free plus app refs make teardown paths delicate; notify-vs-command socket pairing uses PID matching in a local wait queue, so unusual reuse/timing bugs would be hard to diagnose.
- Study notes: this file documents an important lock-ordering design change: snapshot sessions, then do blocking app synchronization outside the global session list lock.
