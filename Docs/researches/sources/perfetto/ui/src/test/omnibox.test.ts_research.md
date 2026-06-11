# Research: sources/perfetto/ui/src/test/omnibox.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/omnibox.test.ts`
- Purpose: Verifies command-palette keyboard navigation, including wraparound behavior at top and bottom of the result list.
- Important symbols/config: Uses `input[ref=omnibox]`, fills `>` to enter command mode, then steps with `ArrowUp`/`ArrowDown` and snapshots each position.
- Dependencies/integration/risk: Focused on omnibox UI state transitions; likely brittle if command ordering changes or the omnibox ref/DOM structure changes.
