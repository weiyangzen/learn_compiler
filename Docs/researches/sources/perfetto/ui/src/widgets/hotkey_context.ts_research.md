# Research: sources/perfetto/ui/src/widgets/hotkey_context.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/hotkey_context.ts`
- Purpose: scoped or document-level hotkey listener wrapper.
- Key symbols: `HotkeyConfig`, `HotkeyContextAttrs`, `HotkeyContext`, `focusable` mode switch, and `onKeyDown` using `checkHotkey()` with Chrome autocomplete-event guard.
- Dependencies/integration: uses `toHTMLElement`, `classNames`, and shared hotkey parsing utilities.
- Risks/study: when `focusable=false`, listeners attach to `document`, so embedding this UI inside a larger host can create hotkey conflicts; redraw is forced after matched callbacks.
