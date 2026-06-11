# Research: sources/perfetto/ui/src/test/track_event_description.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/track_event_description.test.ts`
- Purpose: Verifies help/description popups for several track types, including CPU scheduling, thread state, ftrace, Android logs, and TrackDescriptor descriptions.
- Important symbols/config: Shared helper `getTrackHelpButton`, parameterized test cases, hover over `.pf-track__shell` to reveal help icon.
- Dependencies/integration/risk: Covers discoverability/metadata presentation across diverse track types; brittle to icon markup and hidden-button behavior.
