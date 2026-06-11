# Research: sources/perfetto/src/base/rt_mutex.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/rt_mutex.cc`
- Purpose: platform-specific real-time mutex implementations: Linux PI futex and POSIX priority-inheritance mutex.
- Important symbols: `internal::RtFutex::{LockSlowpath, TryLockSlowpath, UnlockSlowpath}` and `internal::RtPosixMutex`.
- Dependencies: futex syscalls on Linux, pthread priority inheritance APIs, build flags, logging/fatal macros.
- Integration role: backend for `perfetto/ext/base/rt_mutex.h`, allowing code to request priority-inheritance locking where supported.
- Risks: availability is highly platform/API dependent; futex path fatals on unexpected errno, and Android API < 28 is compile-time rejected for POSIX PI mutex.
- Study notes: `TryLockSlowpath` treats `EBUSY` and `EDEADLK` as simple failure for futex PI locks.
