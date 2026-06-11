# Research: sources/perfetto/ui/src/bigtrace/bigtrace_app.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/bigtrace/bigtrace_app.ts`
Purpose: minimal singleton app container for BigTrace, intentionally avoiding full trace/WASM app state. Important symbols: `BigTraceApp.instance`, `omnibox`, and `commands`. Dependencies/integration: creates `OmniboxManagerImpl` and `CommandManagerImpl` from core modules and is consumed by BigTrace UI components. Risk: singleton lifetime means command/omnibox state is global within the BigTrace frontend.
