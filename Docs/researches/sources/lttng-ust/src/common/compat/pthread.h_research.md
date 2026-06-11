# Research: sources/lttng-ust/src/common/compat/pthread.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/compat/pthread.h`
Purpose: runtime wrapper for thread name get/set across OS-specific APIs. It dispatches using configure-defined `HAVE_PTHREAD_*` macros or Linux `prctl` fallbacks, and normalizes length handling against `LTTNG_UST_ABI_PROCNAME_LEN`. Integration role is the project-facing thread-name API used by higher layers without platform `#ifdef`s. Risks: behavior differs subtly by backend, especially error returns for oversize names and Linux fallback semantics.
