# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/hotkey_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/hotkey_demo.ts`
- Purpose: demo for platform-aware hotkey rendering.
- Important symbols/config: `renderHotkey()`, `HotkeyGlyphs`, `hotkey as Hotkey`, `spoof` platform override, `platform` enum (`auto`/`Mac`/`PC`).
- Dependencies/integration: depends on `HotkeyGlyphs`, `Hotkey` type, and showcase helpers.
- Risks/study notes: input `hotkey` is a free-form string from the options UI but cast to `Hotkey`, so type safety is compile-time only here.
