# Research: sources/perfetto/ui/src/public/statusbar.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/statusbar.ts`
- Purpose: public status-bar item registration API.
- Important symbols: `StatusbarItem.renderItem`, optional `popupContent`, `StatusbarManager.registerItem`.
- Integration role: lightweight extension point for compact status indicators and popups.
- Risk/study note: item rendering is callback-based and must stay cheap.
