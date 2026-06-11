# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket.cpp`
Implements the mutex-owning socket wrapper: FD/pid assignment, raw FD access/release, RAII lock acquisition, and `protocol_guard` construction/move. Integration role: small concurrency primitive ensuring UST protocol commands are serialized per app. Study note: `fd()` is intentionally unlocked for logging/non-protocol uses only.
