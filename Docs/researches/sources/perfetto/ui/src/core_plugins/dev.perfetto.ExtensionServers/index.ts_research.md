# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/index.ts`
- Purpose: plugin entrypoint for extension server settings UI, embedder-managed servers, shared-link import flow, and legacy-userscript coexistence.
- Important symbols/config: registers `dev.perfetto.ExtensionServers` setting with `extensionServersSchema`; `loadEmbedderExtServer()` prefetches manifest for internal-user detection; `maybeAddExtServerFromUrl()` decodes `#!?dev.perfetto.ExtensionServers:addServer=<base64>` payloads and routes into add/edit modals.
- Dependencies/integration/risks: integrates settings, analytics dimensions, router cleanup, URL helpers, `initializeServers`, `initializeServerFromManifest`, and `registerLegacyMacroStubs`. Risks: deduplication is location-based only; shared-link parsing catches bad base64 but not `JSON.parse` exceptions explicitly; embedder and user settings can race conceptually but are serialized through async startup flow here.
