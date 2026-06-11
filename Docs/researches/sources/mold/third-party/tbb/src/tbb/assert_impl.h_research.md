# Research: sources/mold/third-party/tbb/src/tbb/assert_impl.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/assert_impl.h`
- Purpose: shared assertion and warning implementation used by TBB and tbbmalloc builds.
- Important symbols/configuration: `assertion_failure_impl`, global `assertion_state`, exported `assertion_failure`, `runtime_warning`.
- Dependencies/integration role: uses `atomic_do_once` instead of `std::call_once` to avoid extra runtime dependencies; writes to `stderr` and aborts on assertion failure.
- Risks/study notes: warning formatting is capped at a fixed 1 KB buffer; one-time assertion handling favors crash-path simplicity over repeated reporting.
