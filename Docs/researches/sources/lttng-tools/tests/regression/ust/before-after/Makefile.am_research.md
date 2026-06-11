# Research: sources/lttng-tools/tests/regression/ust/before-after/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/before-after/Makefile.am`
- Purpose: packages the `test_before_after` script for execution.
- Important symbols/configuration: `noinst_SCRIPTS`, `EXTRA_DIST`, and the usual out-of-tree copy/cleanup hooks.
- Dependencies/integration: integrates a script-only test directory into Automake.
- Risks/study notes: no build logic beyond distribution/copy behavior.
