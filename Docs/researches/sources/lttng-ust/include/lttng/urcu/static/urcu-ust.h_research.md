# Research: sources/lttng-ust/include/lttng/urcu/static/urcu-ust.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/urcu/static/urcu-ust.h`
Purpose: inline “bulletproof” URCU read-side implementation for LGPL-compatible code. Important symbols are the global grace-period counter layout (`LTTNG_UST_URCU_GP_COUNT`, `...PHASE`, `...NEST_MASK`), TLS reader state, `lttng_ust_urcu_reader_state`, and `_lttng_ust_urcu_read_lock`/`_unlock`/`_ongoing`. Dependencies are pthreads plus many URCU headers and external globals/registration functions; risk is concurrency subtlety and the requirement that callers recompile against library changes.
