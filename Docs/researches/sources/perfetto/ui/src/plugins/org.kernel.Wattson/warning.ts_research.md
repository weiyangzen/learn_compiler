# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/warning.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/warning.ts`
- Purpose: inspects trace config metadata to report missing Wattson-related CPU tracing prerequisites and missing real `cpu_idle` counters.
- Important symbols: `FtraceEvent` enum, `missingWattsonCpuConfigs`, `createCpuWarnings`, and `linkify`.
- Dependencies: trace-processor `extract_metadata('trace_config_pbtxt')`, Wattson curve utility module, Mithril rendering, and shared anchor/linkification.
- Integration role: feeds descriptive warning content into CPU estimate track descriptions in the Wattson plugin.
- Risks: config detection uses regexes over pbtxt text, so formatting or equivalent config variants may be missed. The file lacks the standard copyright header present elsewhere.
