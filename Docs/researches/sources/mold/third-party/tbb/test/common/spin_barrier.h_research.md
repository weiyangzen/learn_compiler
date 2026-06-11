# Research: sources/mold/third-party/tbb/test/common/spin_barrier.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/spin_barrier.h`
Provides spin-wait primitives and a reusable barrier/semaphore hybrid for tests. `SpinWaitWhile*` escalates from pause to yield to sleep, `WaitWhileEq` adapts that as a callback, and `SpinBarrier` tracks threads/epochs/lifetime guard with customizable wait/open callbacks. It depends on low-level machine pause helpers and TBB tick support; the main risk is subtle lock-free correctness, especially around `myLifeTimeGuard` and one-shot (`throwaway`) semantics.
