# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/network.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/network.ts`
Purpose: defines the `Network` probe page for Wi-Fi/network ftrace capture. Important symbols: `networkRecordSection()`, `wifiNetworkTracing()`, hardcoded event groups `cfgMacEvents` and `netEvents`, plus `extractEvents()` for free-form driver events. Dependencies/integration: writes ftrace events through `TraceConfigBuilder`, optionally creating a dedicated `ftrace_net` buffer/datasource for packet TX/RX traffic. Risks/study notes: free-form driver events are passed through without validation; only `netEvents` can be isolated into a dedicated buffer, while cfg/mac and custom events still use the default ftrace path.
