# Research: sources/lttng-tools/tests/regression/ust/libc-wrapper/test_libc-wrapper.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/test_libc-wrapper.py`
- Purpose: verifies that running the wrapped program produces `lttng_ust_libc:malloc` and `lttng_ust_libc:free` events.
- Important symbols: enables `lttng_ust_libc*` rules, runs `prog`, and checks both event counters are non-zero.
- Dependencies/integration: depends on wrapper instrumentation and `bt2` event iteration.
- Risks/study notes: presence-only test; it does not validate counts against `N_ITER`.
