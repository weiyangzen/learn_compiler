# Research: sources/perfetto/ui/src/frontend/service_worker_controller.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/service_worker_controller.ts`
- Purpose: main-thread controller for service worker registration, bypassing, lifecycle observation, and UI redraw hooks.
- Key symbols: `BypassCache`, `ServiceWorkerController.install()`, `setBypass()`, `monitorWorker()`, `BYPASS_ID`.
- Dependencies/integration: browser `caches`, `navigator.serviceWorker`, serving-root/version-dir helpers, `raf.scheduleFullRedraw()`, `reportError()`.
- Risks/study notes: localhost defaults to bypass unless user re-enables via `localStorage`; only root-path deployments register SW; bypass state is shared via Cache Storage instead of localStorage/IndexedDB to communicate with the worker.
