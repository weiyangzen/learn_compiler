# Research: sources/mold/third-party/tbb/test/tbb/test_hw_concurrency.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_hw_concurrency.cpp`
- Purpose: verifies that constructing various TBB globals does not implicitly initialize the scheduler or lock in an undesired default concurrency.
- Important symbols/configuration: guarded by `!__TBB_TEST_SKIP_AFFINITY`; declares many global TBB containers, allocators, mutexes, ranges, and utilities; single test checks `utils::limit_number_of_threads` and `this_task_arena::max_concurrency()`.
- Dependencies: large swath of TBB headers plus affinity/concurrency helpers from `common/utils_concurrency_limit.h`.
- Integration role: startup-safety regression test for library objects that may exist at static initialization time in real applications.
- Risks: platform/affinity dependent; if thread-limiting primitives behave differently on an environment, the test may fail even when library semantics are otherwise acceptable.
- Study notes: the interesting part is not the runtime logic but the static global declarations, which intentionally exercise constructors before any explicit scheduler init.
