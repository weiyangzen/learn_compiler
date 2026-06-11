# Research: sources/perfetto/ui/src/test/aggregation.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/aggregation.test.ts`
- Purpose: serial Playwright coverage of aggregation UI for sched, GPU counters, frame timeline, and slices.
- Important flows: area selections by mouse drag; switching aggregation tabs (`CPU by process`); sorting via column-header controls; screenshots of drawer panel states.
- Dependencies: `PerfettoTestHelper`, Playwright `Page`/`Locator`, trace fixture `api34_startup_cold.perfetto-trace`.
- Integration role: end-to-end regression coverage for aggregation rendering and interaction.
- Risk/study note: screenshot- and coordinate-driven tests are sensitive to layout changes and timing.
