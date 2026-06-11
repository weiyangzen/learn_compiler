# Research: sources/lttng-modules/src/probes/lttng.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng.c`
Implements the LTTng logger ABI: a `/dev/lttng-logger` misc device and `/proc/lttng-logger` proc entry that turn user-provided text into trace events.

Important symbols:
`LTTNG_DEFINE_TRACE(lttng_logger, ...)` defines the tracepoint.
`lttng_logger_write()` truncates to 1024 bytes, pins one or two user pages with `get_user_pages_fast()`, emits `trace_lttng_logger(user_buf, count)`, then releases pages.
`lttng_logger_init()` registers the device, proc entry, and initializes generated events via `__lttng_events_init__lttng()`.

Dependencies and integration:
Depends on wrapper VM sync (`wrapper_vmalloc_sync_mappings()`), generated instrumentation in `instrumentation/events/lttng.h`, and kernel file/proc/miscdevice APIs.

Risks/study notes:
The write path traces directly from the user pointer after pinning pages; correctness relies on the tracepoint consumer reading safely from user memory. It only handles at most two pages because messages are capped at 1024 bytes. Cleanup order on init failure is careful but manual.
