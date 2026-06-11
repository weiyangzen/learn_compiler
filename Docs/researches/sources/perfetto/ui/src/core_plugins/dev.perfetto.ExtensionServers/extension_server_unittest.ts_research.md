# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/extension_server_unittest.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/extension_server_unittest.ts`
- Purpose: tests manifest loading, request construction, server initialization, aggregation, and namespace validation for extension servers.
- Important symbols/config: mocked `AppImpl` captures promised additions; `testExtServer()` is the standard fixture; notable regression coverage checks multi-module SQL package coalescing.
- Dependencies/integration/risks: exercises `loadManifest`, `initializeServers`, and `buildFetchRequest`; does not cover Cache API fallback or SSO iframe refresh. Study note: this file documents the intended one-aggregated-call-per-server contract.
