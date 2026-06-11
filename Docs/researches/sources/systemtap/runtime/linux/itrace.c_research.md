# Research: sources/systemtap/runtime/linux/itrace.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/itrace.c`
Purpose: implements user-space instruction tracing via the old `utrace` API, with heavy PowerPC-specific single-step handling. Key symbols/deps: `struct itrace_info`, `usr_itrace_report_*` callbacks, `utrace_ops`, attach/detach in `create_itrace_info()`, global list `usr_itrace_info`, `spinlock_t itrace_lock`, PPC atomic-sequence breakpoint helpers like `handle_ppc_atomic_seq()`. Integration/risk/study: runtime backend for instruction tracing on supported kernels; risks are high because it depends on obsolete utrace internals, task lifetime/RCU correctness, arch quirks, and handwritten user-text breakpoint patching on PPC.
