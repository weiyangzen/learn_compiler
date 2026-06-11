# Research: sources/perfetto/ui/src/widgets/editor.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/editor.ts`
- Purpose: Mithril wrapper around CodeMirror with optional controlled text, language modes, readonly mode, and custom keybindings.
- Key symbols: `EditorAttrs`, `Editor.oncreate()` building `EditorView`, `dispatch(tr, view)` for change propagation, language switch (`perfetto-sql`/`javascript`), and callbacks `onExecute`/`onSave`/`onFormat`/`onUpdate`.
- Dependencies/integration: imports CodeMirror packages, Perfetto SQL language, `removeFalsyValues`, `classNames`, and `editor.scss`.
- Risks/study: controlled mode only syncs when `attrs.text !== latestText`; the wrapper redraws Mithril on command callbacks and text changes, which keeps host UI in sync but can amplify expensive parent redraws.
