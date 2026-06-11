# Research: sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint-weak-test.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-tracepoint/tracepoint-weak-test.c`
Auxiliary compile unit declaring weak hidden symbols and returning their addresses for comparison. Its sole role is supporting `check_weak_hidden()` in the main tracepoint runtime; study note: this is a portability sanity check, not tracing logic.
