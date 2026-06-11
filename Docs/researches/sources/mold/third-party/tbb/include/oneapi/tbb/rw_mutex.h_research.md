# Research: sources/mold/third-party/tbb/include/oneapi/tbb/rw_mutex.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/rw_mutex.h`
Implements a non-fair reader-writer mutex using `waitable_atomic` and address-based waiting. Important symbols are `rw_mutex`, `scoped_lock` alias, lock bits (`WRITER`, `WRITER_PENDING`, `READERS`, `ONE_READER`, `BUSY`), and upgrade/downgrade paths. Depends on scoped-lock helpers, waitable-atomic helpers, profiling, and runtime notify-by-address functions. Integration role: modern blocking RW mutex with writer-pending suppression of new readers. Risks/study notes: bitfield protocol is subtle, especially upgrade semantics and pending-writer wakeups; fairness is explicitly false.
