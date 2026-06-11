# Research: sources/lttng-ust/tests/compile/api1/test-app-ctx/hello.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/test-app-ctx/hello.c`
Purpose: sample that registers a custom dynamic application context provider and emits tracepoints while rotating through dynamic types. Important symbols: thread-local `test_count`, provider callbacks `test_get_size`, `test_record`, `test_get_value`, provider descriptor `myprovider`, register/unregister APIs from internal/public UST context headers; deps: `lttng/ust-events.h`, `lttng/ust-ringbuffer-context.h`, internal `common/ust-context-provider.h`, provider header. Integration role: end-to-end compile/runtime exercise for custom app context serialization and metadata/value paths; risk/study note: this file depends on an internal header and manually mirrors dynamic type sizing/writing logic, so it is a high-value reference for custom context internals.
