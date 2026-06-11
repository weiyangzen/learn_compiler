# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/styles.scss

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/styles.scss`
- Purpose: stylesheet entrypoint for the Ftrace plugin.
- Important configuration: only `@import "ftrace_explorer";`.
- Dependencies: Sass import resolution and `ftrace_explorer.scss`.
- Integration role: ensures explorer styles are bundled when the plugin imports `./styles.scss`.
- Risks: minimal; pure aggregation file.
- Study notes: no standalone selectors live here.
