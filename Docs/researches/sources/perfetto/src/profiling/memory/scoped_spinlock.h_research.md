# Research: sources/perfetto/src/profiling/memory/scoped_spinlock.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/scoped_spinlock.h`
- Purpose: declares a 2-byte ABI-stable spinlock and RAII locker with blocking/try semantics.
- Important symbols/config: `Spinlock { locked, poisoned }`, `static_assert(sizeof(Spinlock) == 2)`, `ScopedSpinlock::Mode`, move support, `blocked_us()`.
- Dependencies/integration: uses atomics and Perfetto logging/assert macros; used in shared-memory metadata where layout stability matters.
- Risks/study notes: poisoning causes acquisition attempts to fail silently by returning an unlocked guard; move-assignment destroys and reconstructs the guard, so ownership transfer semantics are deliberate.
