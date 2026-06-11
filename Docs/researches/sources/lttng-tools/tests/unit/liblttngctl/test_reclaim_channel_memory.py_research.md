# Research: sources/lttng-tools/tests/unit/liblttngctl/test_reclaim_channel_memory.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_reclaim_channel_memory.py`
Purpose: broad API validation for `lttng_reclaim_channel_memory` and its async handle API. It covers bad arguments, missing sessiond, unsupported/nonexistent targets, a live success path, and handle inspection/wait helpers.
Study notes: this is more integration-heavy than other ctypes tests because it creates a real session/channel first and reuses their names across cases. Risk: some assertions accept multiple statuses, reflecting behavior variability; that makes regressions subtler to interpret.
