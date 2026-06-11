# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notifications_blocking_calls_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_sysui_notifications_blocking_calls_metric.py`
- Purpose: synthetic trace covering a set of SystemUI notification-related blocking-call slice names within one async CUJ.
- Important configuration: `blocking_call_names` list includes several `onMeasure` variants and a negative-control `"Should not be in the metric"`.
- Dependencies/integration: consumed by `test_android_sysui_notifications_blocking_calls`.
- Risks/study notes: minimal fixture with no frame markers; intended to validate pure slice-name based aggregation.
