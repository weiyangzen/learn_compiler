# Research: sources/perfetto/ui/src/plugins/com.example.Tabs/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.example.Tabs/index.ts`
Purpose: example plugin showing persistent versus ephemeral trace tabs. Key symbols: `createPersistentTab()` and `createEphemeralTab()` with `trace.tabs.registerTab(...)` and `trace.tabs.showTab(...)`. Dependencies/integration: purely tab-API demo using Mithril render functions. Risks/study notes: no state or cleanup complexity; the ephemeral tab is opened immediately for discoverability.
