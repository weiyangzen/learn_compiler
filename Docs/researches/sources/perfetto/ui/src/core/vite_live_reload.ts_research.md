# Research: sources/perfetto/ui/src/core/vite_live_reload.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/vite_live_reload.ts`
- Purpose: dev-only Vite full-reload interception that batches changed paths and prompts the user before reloading.
- Important symbols/config: `VITE_RELOAD_CANCEL_MSG`, `DEBOUNCE_DELAY_MS`, `initViteLiveReload()`.
- Dependencies/integration: depends on `import.meta.hot` and a `debounce` helper; throws a sentinel error to cancel Vite’s automatic reload.
- Risks/study notes: path display is intentionally abbreviated to the last two path segments. The control flow relies on Vite/error-dialog conventions: throwing is the cancellation mechanism, and a separate filter is expected to suppress the sentinel error from user-visible error UI.
