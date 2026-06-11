# Research: sources/lttng-tools/tests/unit/liblttngctl/test_automatic_memory_reclamation_policy.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_automatic_memory_reclamation_policy.py`
Purpose: exercises getter/setter validation for channel automatic memory reclamation policy, both on mock channel objects and through a live sessiond-backed channel listing. It focuses on null handling, missing extended attributes, unset values, and simple integration.
Study notes: key dependencies are generated `lttng` ctypes bindings, `common.get_channel_instance()`, and `LTTNG_RUNDIR` pointing at the test environment. Risk: the integration half assumes a single channel and directly uses returned channel arrays without extra filtering.
