# Research: sources/lttng-tools/tests/regression/ust/getcpu-override/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/getcpu-override/Makefile.am`
- Purpose: conditionally builds a shared getcpu-override plugin and packages `test_getcpu_override`.
- Important symbols/configuration: plugin build is skipped when `NO_SHARED`; `.la` is forced shared with explicit `rpath`, mirroring the clock-override pattern.
- Dependencies/integration: shared-library support and runtime plugin discovery are required for the test scenario.
- Risks/study notes: another case where build-system behavior is part of the test input.
