# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.scss

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_explorer.scss`
- Purpose: small stylesheet for the tabular Ftrace explorer view.
- Important configuration: monospace font, compact font size, inline color square beside event names.
- Dependencies: class names emitted by `ftrace_explorer.ts`.
- Integration role: visual polish for the Ftrace events tab rather than timeline tracks.
- Risks: minimal; mostly structural nesting assumptions.
- Study notes: `.pf-ftrace-colorbox` mirrors the per-name material color shown in the grid.
