# Research: sources/lttng-tools/tests/perf/find_event.c

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/perf/find_event.c`
- Small helper program that resolves a PMU event name through libpfm, validates that `perf_event_open()` can use it, and prints the raw event code as `r<hex>`.
- Important flow: `pfm_initialize()` → `pfm_get_os_event_encoding()` → `pfm_get_event_info()` → `perf_event_open()`; exit codes distinguish not found (`1`), not actionable (`2`), and hard error (`255`).
- Depends on Linux perf headers and libpfm (`perfmon/perf_event.h`, `pfmlib_perf_event.h`); its output is consumed by the shell test to build `perf:...:raw:` context strings.
- Visible risks: `close()` is used without including `<unistd.h>`, and `PRIx64` is used without including `<inttypes.h>`, so portability/strict-build failures are plausible.
