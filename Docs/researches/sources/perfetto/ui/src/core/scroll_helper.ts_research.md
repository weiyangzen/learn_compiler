# Research: sources/perfetto/ui/src/core/scroll_helper.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/scroll_helper.ts`
- Purpose: helper for scrolling/zooming horizontally in time and vertically to tracks without mutating selection.
- Important symbols/config: `scrollTo`, `focusHorizontalRangePercentage`, `focusHorizontalRange`, `verticalScrollToTrack`.
- Dependencies/integration: delegates horizontal operations to `TimelineImpl` and vertical operations to DOM/workspace/track manager. `SelectionManager.scrollToSelection()` uses this.
- Risks/study notes: instant events are treated specially. Invalid `viewPercentage` only logs and falls back to `0.5`. Vertical scrolling depends on DOM ids matching workspace track node ids.
