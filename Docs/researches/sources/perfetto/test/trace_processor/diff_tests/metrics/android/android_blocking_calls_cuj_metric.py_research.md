# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_metric.py`
- Purpose: broad synthetic corpus for Android CUJ blocking-call metrics, including overlapping CUJs, render-thread work, top-level handlers, named binder transactions, and nested handlers.
- Important symbols: large `blocking_call_names`/`top_level_names`, helpers like `add_cuj_with_blocking_calls`, `add_cuj_with_top_level_slices`, `add_overlapping_cujs_with_blocking_calls`, `add_cuj_with_named_binder_transaction`.
- Dependencies/integration: uses `synth_common` extensively and is the main input for multiple tests: aggregated CUJ metric, unaggregated output, overlapping behavior, and binder naming.
- Risks/study notes: event names are intentionally curated to test inclusion/exclusion rules. This file is best read as a fixture spec for the metric’s matching logic.
