# Research: sources/lttng-tools/tests/regression/ust/high-throughput/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/high-throughput/Makefile.am`
- Purpose: builds a high-event-rate generator and packages both normal and snapshot throughput tests.
- Important symbols/configuration: `gen-events` is built from `main.c`, `tp.c`, `tp.h`; two Python scripts are distributed.
- Dependencies/integration: standard UST test program plus script pairing.
- Risks/study notes: no special build logic, but this directory’s runtime tests are intentionally expensive.
