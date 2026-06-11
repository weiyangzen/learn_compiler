# Research: sources/mold/third-party/tbb/test/common/utils_yield.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils_yield.h`
Tiny portability shim for `yield()`. On platforms with broken `std::this_thread::yield` under libstdc++, it falls back to `sched_yield`; otherwise it re-exports `std::this_thread::yield` into `utils`. It is intentionally minimal but widely reused in spin/cancellation helpers.
