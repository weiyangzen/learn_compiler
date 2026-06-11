# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_interfaces.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_interfaces.ts`
- Purpose: core type contracts for record subpages, probes, and probe settings.
- Important symbols: `RecordSubpage` discriminated union (`PROBES_PAGE`/`SESSION_PAGE`/`GLOBAL_PAGE`), `RecordProbe`, `ProbeSetting`, `supportsPlatform()`.
- Dependencies/integration: foundational API used by page modules, config manager, and recording UI.
- Risks/study notes: comments clearly distinguish shareable session state vs local-only global state; probe IDs must remain stable for serialization.
