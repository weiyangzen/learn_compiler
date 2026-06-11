# Research: sources/lttng-tools/tests/regression/ust/clock-override/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/clock-override/Makefile.am`
- Purpose: conditionally builds a shared clock-override plugin and packages `test_clock_override`.
- Important symbols/configuration: `NO_SHARED` disables plugin build entirely; otherwise `lttng-ust-clock-override-test.la` is built as a shared module with explicit `rpath`; `CLEANFILES` covers the generated `.so` variants in the no-shared branch.
- Dependencies/integration: integrates an override plugin into UST tests; shared-library support is a hard prerequisite for the runtime scenario.
- Risks/study notes: build behavior diverges sharply on `NO_SHARED`. The comment notes libtool/rpath constraints, which are part of making the override discoverable at runtime.
