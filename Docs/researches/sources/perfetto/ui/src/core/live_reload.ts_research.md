# Research: sources/perfetto/ui/src/core/live_reload.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/live_reload.ts`
- Purpose: development live-reload client using server-sent events and a feature-flagged fast-reload path.
- Important symbols: `initLiveReload()`, `reloadCSS()`, `rapidReloadFlag`, `reloadDelayed()`, `changedPaths`, and `kMinTimeBetweenDialogsMs`.
- Dependencies/integration: depends on `EventSource`, DOM stylesheet manipulation, `window.location.reload()`, and the feature-flag registry.
- Risks/study notes: CSS reload assumes a single `link[rel=stylesheet]`; JS/HTML changes batch paths and prompt via `confirm()` unless rapid reload is enabled; repeated reload prompts are throttled for 10 seconds.
