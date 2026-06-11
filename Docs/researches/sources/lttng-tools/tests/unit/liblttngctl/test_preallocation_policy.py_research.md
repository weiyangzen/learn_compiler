# Research: sources/lttng-tools/tests/unit/liblttngctl/test_preallocation_policy.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_preallocation_policy.py`
Purpose: similar ctypes unit coverage for channel preallocation policy. It adds one invalid-value test and checks the default sessiond-backed policy is `PREALLOCATE`.
Study notes: important symbols are `lttng_channel_(get|set)_preallocation_policy` and the live-session enumeration path. Risk: same single-channel assumption as sibling tests, plus reliance on current default policy semantics.
