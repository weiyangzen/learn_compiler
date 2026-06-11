# Research: sources/lttng-modules/src/tests/probes/lttng-test.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/tests/probes/lttng-test.c`
Kernel test module exposing procfs triggers for synthetic LTTng events.

Important symbols:
Defines `lttng_test_filter_event` and `lttng_test_recursive_event` tracepoints.
`trace_test_event()` emits several instances of `trace_lttng_test_filter_event()` with integer, network-endian, array, and string payloads.
Two proc entries, `lttng-test-filter-event` and `lttng-test-recursive-event`, parse an iteration count from user input and trigger the corresponding event(s).
`__lttng_events_init__lttng_test()` initializes generated instrumentation.

Dependencies and integration:
Uses procfs and generated instrumentation in `instrumentation/events/lttng-test.h`. Intended for exercising filters and recursive event behavior in the broader test suite.

Risks/study notes:
This is intentionally synthetic. The network-endian payload preparation suggests tests verify byte-order handling. `wrapper_vmalloc_sync_mappings()` is called before proc entry creation, mirroring other LTTng modules.
