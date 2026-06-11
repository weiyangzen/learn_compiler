# Research: sources/mold/third-party/tbb/cmake/memcheck.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/memcheck.cmake`
Optional Valgrind integration gated by `TBB_VALGRIND_MEMCHECK`. It creates umbrella `memcheck-all`, helper `_tbb_run_memcheck`, and curated `memcheck-short` dependencies, with a special malloc-intercept option for `tbbmalloc` tests. Risk is that it assumes many `memcheck-*` targets exist elsewhere, so enablement is tightly coupled to the unseen test target graph.
