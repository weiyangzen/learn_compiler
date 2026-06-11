# Research: sources/lttng-modules/include/ringbuffer/vatomic.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/vatomic.h`
Abstraction over per-CPU/local vs shared/atomic-long counters. It provides uniform `v_read`, `v_set`, `v_add`, `v_inc`, `_v_dec`, and `v_cmpxchg` operations keyed off `config->sync`.
This header is critical to keeping fast paths generic across synchronization modes. Risks are semantic: callers must know when `_v_dec` is safe and must preserve the invariant that `config` is effectively constant along hot paths.
