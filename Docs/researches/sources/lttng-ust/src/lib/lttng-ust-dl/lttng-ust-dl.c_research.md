# Research: sources/lttng-ust/src/lib/lttng-ust-dl/lttng-ust-dl.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-dl/lttng-ust-dl.c`
Interposes `dlopen`, `dlmopen` (optional), and `dlclose`, forwards to libc via `RTLD_NEXT`, then emits tracepoints describing loaded/unloaded DSOs and their ELF metadata. Important helpers are `_lttng_ust_dl_libc_*`, `lttng_ust_dl_dlopen/dlmopen`, and the call to `lttng_ust_dl_update(LTTNG_UST_CALLER_IP())` after each operation. Risks: runtime depends on `realpath`, `dlinfo`, and ELF helpers succeeding; interposition correctness is sensitive to recursion and late symbol resolution.
