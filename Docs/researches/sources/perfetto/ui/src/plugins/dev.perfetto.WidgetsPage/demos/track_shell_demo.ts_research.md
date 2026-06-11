# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/track_shell_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/track_shell_demo.ts`
- Purpose: demo for `TrackShell` title/subtitle shell, optional buttons/chips, collapsibility, summary/highlight/error states, and multi-track stacking.
- Important symbols/config: `renderTrackShell()`, option destructuring (`buttons`, `chips`, `multipleTracks`, `error`), helper button/chip generators, `error: new Error(...)`.
- Dependencies/integration: `TrackShell`, `Button`, showcase helper.
- Risks/study notes: error state is injected as an actual `Error` object, implying the widget renders error affordances from exception-like input rather than boolean flags.
