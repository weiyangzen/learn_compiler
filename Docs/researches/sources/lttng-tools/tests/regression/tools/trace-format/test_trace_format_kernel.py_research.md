# Research: sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_kernel.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trace-format/test_trace_format_kernel.py`
- Purpose: kernel-domain trace-format parity test that captures a local kernel trace and delegates cross-format comparison to shared helpers.
- Important symbols: `capture_local_kernel_trace()` builds a session, tracks the current PID via `kernel_vpid_process_attribute_tracker`, enables `lttng_test_filter_event`, writes to `/proc/lttng-test-filter-event`, then stops and destroys the session.
- Dependencies/integration: depends on `lttngtest.kernel_module("lttng-test")`, `trace_format_helpers.test_local_trace_all_formats()`, Babeltrace, and kernel-test enablement from `lttngtest._Environment.run_kernel_tests()`.
- Risks/study notes: the PID tracker + procfs write path assumes the helper module emits events attributable to the current process; pretty-output expectations are architecture-specific via `.32` suffix selection.
