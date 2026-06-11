# Research: sources/perfetto/ui/src/frontend/css_constants.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/css_constants.ts`
- Purpose: JS mirror of theme/layout CSS values for code paths that need runtime constants, including tests where CSS variables are unavailable.
- Important symbols/config: mutable exports like `TRACK_SHELL_WIDTH`, `DEFAULT_DETAILS_CONTENT_HEIGHT`, color/font constants, `setTrackShellWidth`, and `initCssConstants`.
- Dependencies/integration: widely consumed across timeline rendering and UI. `initCssConstants` reads CSS custom properties from computed style and populates JS globals.
- Risks/study notes: defaults are placeholder `hotpink` values until initialized. The regex in `getCssNum` is fragile and includes `!important'` oddly; any CSS formatting drift can break parsing.
