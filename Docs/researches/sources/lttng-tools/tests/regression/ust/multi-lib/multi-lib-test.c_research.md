# Research: sources/lttng-tools/tests/regression/ust/multi-lib/multi-lib-test.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/multi-lib-test.c`
- Purpose: generic runtime harness that loads libraries and executes one of several upgrade/loading scenarios.
- Important symbols: `dl_open_all()` loads arbitrary libraries then executes the local callsite; `upgrade_lib()` simulates provider upgrade with `dlopen`/`dlclose`; `upgrade_callsite()` simulates replacing a library that contains the callsite itself; `-t` selects the scenario via `popt`.
- Dependencies/integration: depends on `dlopen`, `dlsym`, `dlclose`, `popt`, and the `HAS_CALLSITES` build-time split.
- Risks/study notes: behavior is intentionally configuration-dependent, with some test numbers declared “not implemented” depending on `HAS_CALLSITES`. Cleanup is minimal on error paths, which is acceptable for a short-lived test harness.
