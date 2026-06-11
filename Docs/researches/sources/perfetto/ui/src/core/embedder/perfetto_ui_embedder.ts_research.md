# Research: sources/perfetto/ui/src/core/embedder/perfetto_ui_embedder.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/embedder/perfetto_ui_embedder.ts`
- Purpose: embedder configuration for official `ui.perfetto.dev` and localhost environments.
- Important symbols/config: `analyticsId = 'G-BD89KT2P3C'`, HTTPS SSO extension server URL, and inherited `defaultPlugins`.
- Dependencies/integration: selected by `createEmbedder()` for official/dev origins.
- Risks/study notes: hardcoded internal extension-server URL is environment-sensitive; branding remains undefined even for official embedder.
