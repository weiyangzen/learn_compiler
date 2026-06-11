# Research: sources/mold/third-party/tbb/test/conformance/conformance_collaborative_call_once.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_collaborative_call_once.cpp`
- Purpose: verifies `collaborative_once_flag` traits and `collaborative_call_once` single-execution behavior under serial, concurrent, and exception-producing scenarios.
- Important symbols/config: trait checks require default constructible but non-copyable/non-movable flag type; concurrent execution uses `utils::SpinBarrier`, `NativeParallelFor`, and `task_group`; exception test is gated by `#if TBB_USE_EXCEPTIONS`.
- Dependencies: `oneapi/tbb/collaborative_call_once.h`, `parallel_for`, `task_group`, plus common test/concurrency utilities.
- Integration role: defines the expected once-only semantics in multi-threaded contexts, including the rule that only the winning caller receives the exception.
- Risks/study notes: the exception test is the sharpest contract point; it distinguishes collaborative participation from exception propagation, which has correctness implications for callers assuming all waiters may see failure.
