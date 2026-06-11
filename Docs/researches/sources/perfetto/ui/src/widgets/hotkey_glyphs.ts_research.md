# Research: sources/perfetto/ui/src/widgets/hotkey_glyphs.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/hotkey_glyphs.ts`
- Purpose: render platform-aware visual keycap glyphs from hotkey strings.
- Key symbols: `HotkeyGlyphs`, `KeycapGlyph`, `Keycap`, `glyphForKey/mod/ctrl/alt/shift`, and `parseHotkey()`/`getPlatform()`.
- Dependencies/integration: uses `Icon`, `classForSpacing`, `classNames`, and `hotkey.scss`.
- Risks/study: unknown/invalid hotkeys render as `???`; platform spoofing is supported explicitly for deterministic display/testing.
