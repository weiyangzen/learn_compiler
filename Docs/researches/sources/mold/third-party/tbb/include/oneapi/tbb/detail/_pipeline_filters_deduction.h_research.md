# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters_deduction.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters_deduction.h`
- Purpose: deduces filter input/output types from callable `operator()` signatures.
- Important symbols: `declare_filter_types`, `filter_body_types`, specializations for const and non-const member call operators.
- Dependencies/integration: consumed by `_pipeline_filters.h` aliases `filter_input` and `filter_output`.
- Constraints: only handles callables whose `operator()` has one argument and a non-overloaded addressable signature matching the specialization set.
- Risks/study notes: generic lambdas, overloaded call operators, or more complex callable forms are outside what is visible here and may require other deduction paths elsewhere.
