# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_static.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_static.py`
Purpose: same coverage idea as the dynamic test, but for the static-archive variant. It does not skip on missing binary, so build availability is treated as mandatory.
Study notes: important configuration is the application path and the `expected_events_common + expected_events_tp_a` set. Risk is strict event-order/content dependence delegated to the common validator.
