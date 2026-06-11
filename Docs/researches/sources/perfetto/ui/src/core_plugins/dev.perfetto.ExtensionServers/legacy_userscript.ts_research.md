# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/legacy_userscript.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/legacy_userscript.ts`
- Purpose: transitional backcompat layer for the old externally hosted `amalgamated.js` userscript and legacy macro names.
- Important symbols/config: `loadLegacyUserscript()` seeds `window.globals` with append-only fields and loads `SCRIPT_URL` with a 5s timeout; `registerLegacyMacroStubs()` suppresses legacy names already provided by extension servers and registers deprecation stubs for the rest.
- Dependencies/integration/risks: ties into `AppImpl.macros()`, command registration, `raf.shutdown()`, and modal UI. Risks: global mutable contract with an external script is brittle; stub suppression compares by macro display name after bracket-prefix stripping, not by stable IDs.
