# Research: sources/perfetto/ui/src/frontend/trace_actions.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/trace_actions.ts`
- Purpose: user-facing trace actions for conversion, download, and metatracing lifecycle.
- Key symbols: `convertTraceToSystrace()`, `convertTraceToJson()`, `downloadTrace()`, `toggleMetatrace()`, `recordMetatrace()`, `finaliseMetatrace()`.
- Dependencies/integration: analytics, trace-source discrimination, download helpers, conversion worker APIs, metatracing core APIs, modal confirmation for low-precision WASM timers.
- Risks/study notes: download/share support is intentionally source-type dependent; metatrace precision warning hinges on `crossOriginIsolated` or HTTP RPC engine mode.
