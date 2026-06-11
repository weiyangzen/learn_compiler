# Research: sources/lttng-modules/include/wrapper/kref.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/kref.h`
Backfill for safe-ish `kref_get` behavior. On newer kernels it simply calls `kref_get`; on older kernels it uses `atomic_add_unless` to avoid overflow.
Important symbol is `lttng_kref_get`. The header comments note GPL derivation from kernel list/RCU code, which matters for licensing context but not behavior.
