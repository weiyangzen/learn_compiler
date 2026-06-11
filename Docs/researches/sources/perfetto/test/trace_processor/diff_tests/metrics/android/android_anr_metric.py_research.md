# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_anr_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_anr_metric.py`
- Purpose: synthetic trace covering multiple ANR-report patterns and subject strings for the Android ANR metric.
- Important configuration: system_server PID `1234`; emits paired `ErrorId:` and `Subject(for ErrorId ...)` atrace counters for many ANR categories, including broadcasts, input timeout, foreground service, job service, GPU hang, watchdog, etc.
- Dependencies/integration: built with `synth_common.add_atrace_counter`; consumed by `test_anr_metric`.
- Risks/study notes: heavily string-driven. It intentionally includes missing PID/subject variants to test parser robustness and classification fallbacks.
