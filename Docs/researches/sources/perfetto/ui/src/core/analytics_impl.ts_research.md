# Research: sources/perfetto/ui/src/core/analytics_impl.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/analytics_impl.ts`
- Purpose: GA4-backed analytics implementation plus no-op fallback and referrer normalization.
- Important symbols/config: `initAnalytics(...)` gates enablement on testing/embedded/user settings/embedder analytics ID; `AnalyticsInternal` adds `addDimension` and `initialize`; `AnalyticsImpl.initialize()` injects `gtag.js`, resolves deferred dimensions, and sends manual `page_view`.
- Dependencies/integration: uses `Router.parseUrl`, `VERSION`, `getCurrentChannel`, `TraceCategories`, and browser globals `window`, `document`, `localStorage`.
- Risks/study notes: non-URL `referrer` query params are converted to synthetic `https://*.example.com/...` values; dimensions cannot be added after initialization; error logging truncation is driven by GA field limits but only documented in comments.
