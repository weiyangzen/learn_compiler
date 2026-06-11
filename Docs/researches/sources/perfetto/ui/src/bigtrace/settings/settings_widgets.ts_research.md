# Research: sources/perfetto/ui/src/bigtrace/settings/settings_widgets.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/settings_widgets.ts`
Maps setting types to concrete Mithril form controls. `renderSetting()` handles number, string, SQL-editor string, boolean checkbox, enum select, multi-select popup, and string-array textarea, mostly committing on each keystroke to avoid redraw/blur races. Risks: textarea only commits on blur, boolean handling depends on DOM label structure, and unsupported types fall back to a raw string message.
