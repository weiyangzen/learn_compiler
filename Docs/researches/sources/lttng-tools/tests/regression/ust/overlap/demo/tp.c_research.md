# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/tp.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/tp.c`
Purpose: probe object generator for `ust_tests_demo.h`. It exists solely to emit the provider probe code with `TRACEPOINT_CREATE_PROBES`.
Study notes: integration role is build-time separation of declarations from generated probe objects. Risk is low; changing the included header changes the generated provider binary.
