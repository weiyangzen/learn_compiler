# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_timer.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_timer.py`
Purpose: validates that the stall watchdog timer can repair stalled buffers without needing session destruction, contrasting enabled vs disabled watchdog behavior. With watchdog disabled, the test intentionally expects trace-stat mismatch until a forced stop.
Study notes: the critical branch is `disable_watchdog`, which changes channel creation and whether the test waits for `session.rotate(wait=True)` or forces `session.stop()`. Risk: timing assumptions (`10 * watchdog period`) can become flaky on slow systems.
