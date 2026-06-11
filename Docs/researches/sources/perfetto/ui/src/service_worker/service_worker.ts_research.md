# Research: sources/perfetto/ui/src/service_worker/service_worker.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/service_worker/service_worker.ts`
- Purpose: service worker implementing offline caching, versioned asset installation, same-origin/external-request firewalling, and special `/_open_trace/...` upload-to-open flow.
- Important symbols/config: `CACHE_NAME`, `OPEN_TRACE_PREFIX`, `INDEX_TIMEOUT_MS`, `INSTALL_TIMEOUT_MS`, `ALLOWLISTED_DOMAINS`, `checkFirewall`, `handleHttpRequest`, `handleOpenTraceRequest`, `installAppVersionIntoCache`, `fetchWithTimeout`.
- Dependencies: Service Worker APIs (`caches`, `clients`, fetch events, `Request`, `Response`, `FormData`), manifest JSON at `${version}/manifest.json`.
- Integration role: production infrastructure code for offline UI availability and safe loading of traces posted into the app.
- Risks: firewall policy is restrictive and rule-based; legitimate external requests can be blocked if not allowlisted. `postedFiles` is in-memory only, so the POST-to-GET handoff relies on the worker surviving long enough. Cache/version logic is complex and critical.
