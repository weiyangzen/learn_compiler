# Research: sources/lttng-tools/tests/regression/tools/clear/test_ust.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/clear/test_ust.py`
- Large matrix test for `lttng clear` across local, streaming, live, and snapshot sessions, with both `PerUID` and `PerPID` buffer sharing, optional double-clear, rotations, and stop-before-clear variants.
- Important helpers are `do_clear()` and `compare_expected_event_count_tuples()`. Each test sets up a session, generates events via the wait-trace app, invokes clear/rotate sequences, and validates resulting event counts using `lttngtest.count_events()` or live viewer message counts.
- Dependencies include `lttngtest`, relayd/live viewer support, snapshot support, and the test application’s coordination hooks (`wait_before_exit`, `wait_before_last_event`, `touch_*` files).
- Visible risks: the combinatorial matrix is large and expensive, several tests are partially skipped by argument combinations, and `test_ust_local_no_event()` contains an orphan `tap.test` line, so its “trace directory should be empty” comment is not actually enforced.
