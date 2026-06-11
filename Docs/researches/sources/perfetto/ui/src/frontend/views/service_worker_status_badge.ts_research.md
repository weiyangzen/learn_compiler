# Research: sources/perfetto/ui/src/frontend/views/service_worker_status_badge.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/service_worker_status_badge.ts`
- Purpose: sidebar footer badge showing service worker support/install/bypass state and allowing double-click toggle.
- Key symbols: `ServiceWorkerStatusBadge`, local `toggle()` flow, modal confirmation for disabling.
- Dependencies/integration: uses `app.serviceWorkerController`, `navigator.serviceWorker.controller`, sidebar badge CSS, modal UI.
- Risks/study notes: re-enable path calls `ctl.setBypass(false)` without awaiting reload; disable action explicitly reloads and discards current UI state; discoverability is low because toggle is on `ondblclick`.
