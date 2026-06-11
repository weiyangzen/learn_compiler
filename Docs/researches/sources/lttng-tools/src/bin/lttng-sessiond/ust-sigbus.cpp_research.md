# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.cpp`
- Purpose: exports sessiond-side UST SIGBUS handling glue.
- Important symbols: `DEFINE_LTTNG_UST_SIGBUS_STATE()` emits exported UST SIGBUS state; `lttng_ust_handle_sigbus(void *address)` delegates to `lttng_ust_ctl_sigbus_handle`.
- Dependencies/integration: tied directly to liblttng-ust control/sigbus support and likely used around mmap-backed buffer access.
- Risks/study notes: minimal wrapper; correctness mostly depends on external signal-handling setup and ABI expectations.
