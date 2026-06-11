# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/jank_colors.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/jank_colors.ts`
- Purpose: single-source jank color constant.
- Important symbols: `JANK_COLOR = makeColorScheme(new HSLColor([343, 100, 43]))`.
- Dependencies/integration: reused by multiple Chrome scroll-jank tracks.
- Risks/study notes: trivial module, but centralizes color consistency across related tracks.
