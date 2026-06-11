# Research: sources/perfetto/ui/src/plugins/com.example.SidePanel/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.example.SidePanel/index.ts`
Purpose: example plugin for side-panel tab registration. Key symbols: two `trace.sidePanel.registerTab(...)` calls, one static tab and one local-state counter tab, plus commands to show each tab. Dependencies/integration: uses Mithril, `Button`, `ButtonVariant`, and the accompanying SCSS. Risks/study notes: `count` is ephemeral local state and resets on reload; tool-less UI example, no persistence or cancellation concerns.
