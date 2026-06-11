# Research: sources/perfetto/ui/src/test/ftrace_tracks_and_tab.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/ftrace_tracks_and_tab.test.ts`
- Purpose: serial screenshot tests for ftrace track-group expansion and the ftrace drawer tab.
- Important flows: open `api34_startup_cold.perfetto-trace`, toggle `Ftrace Events`, open “More Tabs”, choose `Ftrace Events`.
- Integration role: verifies both timeline and tab-based entry points for ftrace data.
- Risk/study note: mostly smoke coverage with visual assertions.
