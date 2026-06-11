# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/demo.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/demo.c`
Purpose: executable trace emitter that fires events from three providers (`ust_tests_demo`, `ust_tests_demo2`, `ust_tests_demo3`) after optional startup delay. It exercises dynamic probe overlap by combining direct provider inclusion with runtime-loaded provider libs.
Study notes: important configuration is `TRACEPOINT_DEFINE` plus `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; payload coverage includes integers, arrays, strings, network-endian ints, and floats through `ust_tests_demo2:loop`. Risk is that this file assumes the probe definitions and dynamic-linkage model remain compatible across all three headers.
