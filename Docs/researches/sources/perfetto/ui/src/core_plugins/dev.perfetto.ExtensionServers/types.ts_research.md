# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/types.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/types.ts`
- Purpose: single source of truth for extension-server persisted config and fetched resource schemas.
- Important symbols/config: discriminated unions for GitHub/HTTPS auth and server types; `.meta({secret: true})` marks secret fields; defines `manifestSchema`, `macrosSchema`, `sqlModulesSchema`, `protoDescriptorsSchema`, and derived TS types.
- Dependencies/integration/risks: depends on shared `macroSchema`; consumed by settings, fetch validation, and shared-link parsing. Risk: comments document intended export/secret handling, but enforcement is outside this file except for `stripSecrets()` in plugin code.
