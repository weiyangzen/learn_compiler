# Research: sources/perfetto/ui/src/core/app_impl.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/app_impl.ts`
- Purpose: top-level application singleton managing global services, embedder behavior, trace lifecycle, startup settings, and trace opening flows.
- Important symbols: `AppImpl.initialize()/instance`, service fields (`omnibox`, `commands`, `pages`, `plugins`, `analytics`, `taskTracker`, etc.), `openTrace*` overloads, `openTraceAsyncLimiter`, and promise-backed registries for SQL packages/proto descriptors/macros.
- Dependencies/integration: composes many core managers, `createEmbedder`, `initAnalytics`, `loadTrace`, `featureFlags`, settings, and `TraceImpl`.
- Risks/study notes: `openTrace` deliberately serializes trace loads to avoid registry corruption; `ARRAY_BUFFER` sources defensively normalize accidental `Uint8Array` inputs; current trace may be swapped mid-`loadTrace`, which comments call out as necessary but subtle.
