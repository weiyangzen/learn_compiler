# Research: sources/perfetto/ui/src/frontend/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/index.ts`
- Purpose: main Perfetto UI bootstrapper covering CSP setup, settings registration, app initialization, CSS/font loading, Mithril mount, plugin activation, RPC detection, service worker install, and test idle hook wiring.
- Key symbols/config: `CSP_WS_PERMISSIVE_PORT` feature flag, `setupContentSecurityPolicy()`, `main()`, `onCssLoaded()`, `onWindowLoaded()`, `maybeChangeRpcPortFromFragment()`, theme/startup-command/settings registrations, `ThemeProvider`, `UiMain`, plugin lists `CORE_PLUGINS`/`NON_CORE_PLUGINS`.
- Dependencies/integration: central coordinator for `AppImpl`, router, analytics, Mithril/RAF mount, RPC engine, service worker, modal/dialogs, hotkeys, settings, assets, and trace URL/postMessage flows.
- Risks/study notes: CSP and RPC behavior are route/flag dependent; startup commands and theme force remounts through keying; route-triggered trace opening is intentionally delayed until HTTP RPC probe completes to avoid clobbering existing TP state.
