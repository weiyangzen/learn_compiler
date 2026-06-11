# Research: sources/perfetto/ui/src/components/json_settings_editor.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/json_settings_editor.ts`
- Purpose: generic JSON editor for a typed `Setting<T>`, with Zod schema validation plus optional business-rule validation.
- Important symbols: `JsonSettingsEditorOptions<T>`, `JsonSettingsEditor<T>`, `validateAndSetError()`, `handleSave()`, `isSaveDisabled()`.
- Dependencies/integration: uses `Editor`, `Callout`, `Button`, `Setting<T>`, and `zod` parsing.
- Risks/study notes: `initializeTextValue()` only populates text once per editor instance, so external setting changes or reusing one editor for a different setting will not auto-refresh the buffer; save state is string-diff based, not semantic-diff based.
