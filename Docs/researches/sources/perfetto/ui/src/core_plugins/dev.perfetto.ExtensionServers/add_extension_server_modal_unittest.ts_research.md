# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/add_extension_server_modal_unittest.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/add_extension_server_modal_unittest.ts`
- Purpose: verifies the modal’s “shared link requires confirmation” fetch behavior.
- Important symbols/config: mocks `global.fetch`; `PREFILL` simulates untrusted shared-link input, `EXISTING` simulates normal edit flow; uses a simple `flushAsync()` helper for queued async work.
- Dependencies/integration/risks: tests constructor/`confirmLoad()` behavior by reaching into a nominally private method. Risk: limited coverage for validation, auth-specific empty checks, and module selection behavior.
