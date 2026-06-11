# Research: sources/mold/third-party/tbb/test/conformance/conformance_task_group_context.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_task_group_context.cpp`
Purpose: basic API coverage for `task_group_context` construction modes, trait flags, FP setting capture, cancellation, reset, and trait access. Important configuration is use of `bound` and `isolated` kinds combined with `default_traits | fp_settings | concurrent_wait`.
Dependencies/integration: minimal dependency surface: `oneapi/tbb/task_group.h`, `common/test.h`, `common/utils.h`. Risks/study notes: coverage is intentionally shallow and leaves a TODO for parent-context construction, so this file is best read as API-presence confirmation rather than exhaustive semantic validation.
