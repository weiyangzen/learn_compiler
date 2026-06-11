# Research: sources/lttng-tools/tests/unit/liblttngctl/test_watchdog_timer.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_watchdog_timer.py`
Purpose: ctypes unit coverage for channel watchdog timer interval getters/setters, including null handling, absent extended attributes, mock set/get, and a simple live-session validation of the default interval. It tests both pure API and sessiond integration behavior.
Study notes: the integration path enumerates session domains/channels similarly to sibling tests. Risk: `test_get_watchdog_timer_no_timer_set()` appears to assign `lttng.type` instead of `domain_instance.type`, which makes that setup suspicious and worth double-checking.
