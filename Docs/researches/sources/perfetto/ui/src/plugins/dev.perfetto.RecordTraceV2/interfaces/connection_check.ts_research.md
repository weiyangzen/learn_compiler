# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/connection_check.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/connection_check.ts`
- Purpose: types for transport/provider preflight diagnostics.
- Important symbols: `WithPreflightChecks`, `PreflightCheckResult`, `PreflightCheck`.
- Dependencies/integration: used by targets/providers to surface actionable setup status to the record UI.
- Risks/study notes: `remediation` supports custom Mithril UI, but most current implementations only populate `status`.
