# Research: sources/lttng-tools/src/bin/lttng-sessiond/thread.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/thread.cpp`
Implements a reference-counted thread wrapper with global list tracking, creation, shutdown/join, cleanup callback invocation, and orphan shutdown. Important symbols are `lttng_thread`, `thread_list`, `lttng_thread_create/get/put/shutdown`, `_lttng_thread_shutdown()`, and `lttng_thread_list_shutdown_orphans()`. Integration role: centralizes thread lifecycle and guarantees reverse-order shutdown via list-head insertion. Risks/study notes: shutdown is explicitly single-use; cleanup runs only on final ref release; orphan shutdown skips threads with external refs, so leaks/ref bugs change shutdown behavior.
