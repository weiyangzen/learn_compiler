# Research: sources/mold/third-party/tbb/src/tbb/semaphore.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/semaphore.h`
- Purpose: cross-platform counting semaphore and performance-focused binary semaphore abstractions.
- Important symbols/config: platform-specific `semaphore` implementations for Windows, Apple GCD, and POSIX `sem_t`; futex support on Unix via `__TBB_USE_FUTEX`; `binary_semaphore` variants for Win/Event, Win/SRW, Apple alias, Unix futex, and Unix sem_t.
- Dependencies/integration/risk: this header is foundational for monitors and thread coordination. Futex `binary_semaphore` uses a 3-state integer (`0` open, `1` closed/no waiters, `2` closed/maybe waiters) based on Drepper’s pattern. Risk areas are platform divergence and subtle semantics of `binary_semaphore`: its `P/V` polarity is inverted relative to a counting semaphore’s initial value expectations.
