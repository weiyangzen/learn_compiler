# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/add_extension_server_modal.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/add_extension_server_modal.ts`
- Purpose: add/edit modal UI for extension server configuration, module discovery, auth entry, and shared-link confirmation.
- Important symbols/config: `AddExtensionServerModal` tracks `userInput`, `loadedState`, `awaitingConfirmation`, and `deferredInitialModules`; `AsyncLimiter` plus `debounce(..., 250)` serializes manifest fetches; `canSave()` requires non-empty input, successful manifest load, and at least one enabled module.
- Dependencies/integration/risks: uses Mithril form widgets, `loadManifest`, `normalizeHttpsUrl`, modal helpers, and `ExtensionServer`/`UserInput` types. Risks: auth fields are held client-side in component state; `validateHttpsUrl()` only rejects explicit non-HTTPS protocols, so bare hosts are auto-promoted later; manifest fetch errors are collapsed into generic user-facing strings.
