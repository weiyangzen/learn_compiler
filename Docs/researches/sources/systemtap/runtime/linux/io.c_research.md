# Research: sources/systemtap/runtime/linux/io.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/io.c`
Purpose: implements warnings, errors, and debug message emission. Key symbols/deps: `_stp_vlog()` routes WARN/ERROR to `_stp_ctl_log_werr()` and DBUG to per-CPU print buffers via `_stp_print_trylock_irqsave()`, `_stp_reserve_bytes()`, `__stp_print_flush()`, and `_stp_log_pcpu`; wrappers `_stp_warn`, `_stp_error`, `_stp_softerror`, `_stp_dbug`, `_stp_exit`. Integration/risk/study: central operator-facing diagnostics path; study lockless/reentrant logging constraints and note `_stp_error()` also transitions the session toward exit.
