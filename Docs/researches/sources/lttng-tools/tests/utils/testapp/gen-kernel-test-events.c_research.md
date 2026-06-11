# Research: sources/lttng-tools/tests/utils/testapp/gen-kernel-test-events.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-kernel-test-events.c`
Purpose: helper process that waits for a sync file, then writes a requested event count to `/proc/lttng-test-filter-event` to trigger kernel-side test events.

Important symbols/configuration: `LTTNG_MODULES_FILE`, `wait_on_file(start_file)`, `open`/`write`/`close`, and CLI `PATH_WAIT_FILE NR_EVENTS`.

Dependencies/integration: depends on `utils.h` wait helper and on a kernel test module exposing `/proc/lttng-test-filter-event`.

Risks: procfs path is hard-coded and Linux-specific; failure modes are basic `perror`; correctness depends on the kernel module contract that the write payload is a NUL-terminated count string.

Study notes: this is specifically for kernel tracer tests and PID tracker scenarios where event generation must be externally synchronized.
