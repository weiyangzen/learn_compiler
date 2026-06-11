# Research: sources/perfetto/ui/src/frontend/home_page.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/home_page.ts`
- Purpose: landing page component for opening traces, navigating to recording, viewing shortcuts, switching channels, and toggling dark mode.
- Important symbols/config: `HomePage`, `ChannelSelect`, fallback keyboard layout mapping, and `Hints`.
- Dependencies/integration: connects channel-management helpers, commands/router, settings, theme toggle, assets, keyboard layout API, and shared button/link widgets.
- Risks/study notes: home-page shortcuts mirror `KeyMapping` rather than hardcoded glyphs where layout-sensitive. Channel switching only takes effect after reload, which is surfaced explicitly in the UI.
