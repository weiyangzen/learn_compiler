# Research: sources/lttng-tools/tests/perf/test_perf_raw.in

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/perf/test_perf_raw.in`
- Shell TAP test for raw perf contexts in both UST and kernel tracing.
- Key helpers are `test_ust_raw()` and `test_kernel_raw()`: each resolves a PMU via `find_event`, creates an LTTng session/channel/event, adds a raw perf context, produces activity, and validates the resulting trace name.
- Depends on `tests/utils/utils.sh`, `lttng`, the `find_event` helper, the test application in `tests/utils/testapp`, and the kernel module `lttng-test` for the kernel path.
- Risks/study notes: flow control and cleanup rely on sourced utility functions rather than traps, and variable quoting is uneven (`test -z $HAVE_LIBPFM`, direct command substitutions), so odd environment values could cause brittle behavior.
