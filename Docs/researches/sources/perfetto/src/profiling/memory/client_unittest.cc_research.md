# Research: sources/perfetto/src/profiling/memory/client_unittest.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_unittest.cc`
- Purpose: unit-tests low-level client helpers for stack range discovery, main-thread assumptions, and retry-count calculation.
- Important cases: `GetThreadStackRangeBase`, `GetSigaltStackRange`, `GetMainThreadStackRange`, `IsMainThread`, and `GetMaxTries*` variants.
- Dependencies: POSIX signal/altstack behavior, threads, `ClientConfiguration`, GoogleTest.
- Integration role: documents environment assumptions that the allocation hot path relies on.
- Risks surfaced: tests explicitly note the implementation assumes downward-growing stacks; sanitizer builds disable the altstack test.
- Study notes: the `IsMainThread` test encodes an important Android/Linux assumption used elsewhere: `getpid() == GetThreadId()` for the main thread.
