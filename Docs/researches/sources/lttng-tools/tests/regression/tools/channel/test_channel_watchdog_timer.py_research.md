# Research: sources/lttng-tools/tests/regression/tools/channel/test_channel_watchdog_timer.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/channel/test_channel_watchdog_timer.py`
- Test suite for the channel watchdog timer feature.
- It checks domain/ownership restrictions, validates `lttng list` MI output through `session_watchdog_timer_interval_value()`, and verifies save/load persistence of the `watchdog_timer_interval` attribute.
- Depends on `lttngtest` and direct parsing of machine-interface XML through private helpers like `_mi_get_in_element`.
- Visible risks: `test_domain_and_ownership()` creates multiple sessions without local destruction, so cleanup is deferred to the outer loop, and correctness is asserted mostly via MI metadata rather than end-to-end runtime behavior.
