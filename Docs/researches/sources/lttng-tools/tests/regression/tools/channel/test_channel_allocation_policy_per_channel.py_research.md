# Research: sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_channel.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_allocation_policy_per_channel.py`
- Functional test suite for `enable-channel --buffer-allocation=per-channel` across normal, snapshot, and live sessions.
- Key checks: single stream creation, absence of implicit `cpu_id`, correctness when `cpu_id` is added explicitly, and rejection in the kernel domain. Helpers like `trace_stream_count()` and `trace_stream_all_context_values()` inspect filesystem output and decoded bt2 events.
- Depends on `lttngtest`, `bt2`, live viewer support, relayd for live mode, and the wait-trace test application.
- Visible risks: helper `make_ust_per_channel_buffers_or_fail()` implicitly uses global `tap`, streamed-session output discovery relies on a filename-prefix heuristic, and `run_test()` unconditionally destroys `session` in `finally`, which is fragile if creation fails early.
