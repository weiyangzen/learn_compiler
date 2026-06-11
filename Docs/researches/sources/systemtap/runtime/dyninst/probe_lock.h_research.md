# Research: sources/systemtap/runtime/dyninst/probe_lock.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/probe_lock.h`
Implements probe lock acquisition/release using `pthread_rwlock_*`, with disabled trylock/skip-count logic behind `#if 0`. It bridges generated global-locking semantics into dyninst userspace. Main risk is blocking behavior differing from kernel trylock/time-limit expectations, which can change probe latency or deadlock characteristics.
