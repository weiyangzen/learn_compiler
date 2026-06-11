# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo3.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo3.h`
Purpose: declares a minimal `done` event for provider `ust_tests_demo3`. It mainly exists to create a third provider/library combination in the overlap scenario.
Study notes: carries only a single integer field and a warning loglevel. Risk is minimal; its value is in provider separation, not payload complexity.
