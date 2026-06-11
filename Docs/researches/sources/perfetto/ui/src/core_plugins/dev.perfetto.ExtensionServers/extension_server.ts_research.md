# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/extension_server.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/extension_server.ts`
- Purpose: fetch/build/initialize extension server resources: manifest, macros, SQL modules, and proto descriptors, with caching and error aggregation.
- Important symbols/config: `buildFetchRequest()` handles GitHub raw/API endpoints plus HTTPS auth modes; `fetchWithCache()` is network-first with Cache API fallback and explicit no-cache-on-HTTP-error behavior; `initializeServerFromManifest()` coalesces per-module loads into one `addMacros`, one `addSqlPackages`, and one `addProtoDescriptors` call per server.
- Dependencies/integration/risks: depends on `fetchWithTimeout`, Zod schemas from `types.ts`, `AppImpl` add* hooks, Base64 utilities, and modal UI for aggregated errors. Risks: namespace validation is strict and silently drops bad modules into aggregated errors; SSO refresh relies on hidden-iframe cookie flow and a 10s timeout; SQL-package coalescing is critical because backend registration overwrites by package name.
