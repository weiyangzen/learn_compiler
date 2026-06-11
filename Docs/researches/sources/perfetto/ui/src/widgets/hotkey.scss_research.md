# Research: sources/perfetto/ui/src/widgets/hotkey.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/hotkey.scss`
- Purpose: visual styling for rendered hotkey glyphs and keycaps.
- Key symbols/config: `kbd.pf-keycap`, spacing modifier `pf-spacing-large`, and `.pf-hotkey` inline-flex layout.
- Dependencies/integration: used by `HotkeyGlyphs`, `KeycapGlyph`, and `Keycap`.
- Risks/study: inherits surrounding font by design, except icons rendered inside keycaps come from the icon widget.
