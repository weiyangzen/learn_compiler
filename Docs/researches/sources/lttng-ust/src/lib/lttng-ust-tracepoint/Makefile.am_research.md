# Research: sources/lttng-ust/src/lib/lttng-ust-tracepoint/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/Makefile.am`
Build rules for `liblttng-ust-tracepoint.la`, the tracepoint registration/runtime core. It includes `tracepoint-weak-test.c` specifically to validate weak hidden symbol behavior at runtime and links against common/URCU support; study note: `-no-undefined` and versioned ABI make this a central stable runtime component.
