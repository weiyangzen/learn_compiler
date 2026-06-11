# Research: sources/perfetto/ui/src/bigtrace/index.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/bigtrace/index.ts`
Purpose: BigTrace frontend entrypoint that initializes globals, assets, CSP, routing, theming, layout, command registration, and mounting. Important symbols: `main()`, `setupContentSecurityPolicy()`, `BigTraceLayout`, `BigTraceRoot`, `registerCommands()`, and bridge globals like `sidebarToggleFn`. Dependencies/integration: imports `static_initializers` first, loads CSS manually, mounts Mithril root, registers global error handlers, hotkeys, routes, and BigTrace-specific commands. Risks/study notes: CSP is injected as a meta tag at runtime; service workers are explicitly unregistered; query page is kept mounted across route changes to preserve grid state.
