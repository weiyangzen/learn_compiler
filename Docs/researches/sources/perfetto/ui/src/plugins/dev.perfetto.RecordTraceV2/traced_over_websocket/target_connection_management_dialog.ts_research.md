# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/target_connection_management_dialog.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/traced_over_websocket/target_connection_management_dialog.ts`
Purpose: modal flow for manually adding/removing websocket-backed traced targets. Important symbols: `showTracedConnectionManagementDialog()`, `TracedConnectioManagementDialog`, `resultPromise`, `testConnection()`, and URL normalization rules. Dependencies/integration: mutates `TracedWebsocketTargetProvider.targets`, uses `PreflightCheckRenderer` for live connectivity checks, and resolves a selected `TracedWebsocketTarget` back to the caller. Risks/study notes: accepted input formats are narrow; naming has a consistent `Connectio` typo but is otherwise harmless; target management directly mutates provider state rather than going through an abstraction.
