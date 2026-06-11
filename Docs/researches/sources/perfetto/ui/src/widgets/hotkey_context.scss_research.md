# Research: sources/perfetto/ui/src/widgets/hotkey_context.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/hotkey_context.scss`
- Purpose: focus-ring and sizing styles for keyboard-hotkey capture contexts.
- Key symbols/config: `.pf-hotkey-context`, `--show-focus-ring` modifier using `:focus-within::after`, and `--fill-height`.
- Dependencies/integration: emitted by `HotkeyContext`.
- Risks/study: focus ring uses an overlay pseudo-element with `z-index: 10`; comments acknowledge broader z-index coupling.
