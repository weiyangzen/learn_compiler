# Research: sources/lttng-tools/src/bin/lttng-sessiond/thread.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/thread.hpp`
Public API for the thread wrapper in `thread.cpp`, defining callback types and the create/get/put/shutdown/orphan-shutdown interface. Integration role: lightweight contract used by subsystem launcher code such as the timer thread. Study note: comments encode the lifetime rule that cleanup happens after join to avoid races with thread/shutdown callback users.
