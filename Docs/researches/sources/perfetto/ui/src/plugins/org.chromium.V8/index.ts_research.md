# Research: sources/perfetto/ui/src/plugins/org.chromium.V8/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.V8/index.ts`
- Purpose: enables V8-specific tabs only when the loaded trace actually contains relevant data.
- Important symbols: plugin id `org.chromium.V8`; tab URIs `org.chromium.V8#V8RuntimeCallStatsTab` and `org.chromium.V8#V8SourcesTab`; probe methods `hasAnyRCSData` and `hasAnyV8SourceData`.
- Dependencies: `trace.engine.query`, `trace.tabs.registerTab`, `trace.tabs.addDefaultTab`, `V8RuntimeCallStatsTab`, `V8SourcesTab`, and SQL module `v8.jit`.
- Integration role: conditional feature activation avoids showing empty tabs on traces without V8 data.
- Risk/study note: every trace load performs probe queries up front; failures in module inclusion or SQL availability would block tab registration.
