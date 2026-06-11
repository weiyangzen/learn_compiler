# Research: sources/lttng-tools/tests/regression/kernel/test_high_throughput.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/kernel/test_high_throughput.py`
- Stress test that verifies `received + discarded == expected` under heavy kernel tracepoint load.
- Creates a kernel session, pins the test process to one CPU with `taskset`, loads `lttng-test`, concurrently writes to `/proc/lttng-test-recursive-event`, then counts `bt2` event and discarded-event messages.
- Dependencies are `lttngtest`, `bt2`, the kernel module, and a kernel-enabled test environment.
- Visible risks: it uses private Babeltrace classes (`bt2._EventMessageConst`, `bt2._DiscardedEventsMessageConst`) and has a stray `print(test_utils_import_path)`, so output stability and future bt2 compatibility are weak points.
