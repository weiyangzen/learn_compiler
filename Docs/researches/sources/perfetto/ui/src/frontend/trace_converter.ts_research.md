# Research: sources/perfetto/ui/src/frontend/trace_converter.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/trace_converter.ts`
- Purpose: worker bridge for heavy trace conversions/downloads/open-in-legacy flows.
- Key symbols: message union `Args`, `makeWorkerAndPost()`, `convertTraceToJsonAndDownload()`, `convertTraceToSystraceAndDownload()`, `convertToJson()`, `convertTraceToPprofAndDownload()`.
- Dependencies/integration: loads `traceconv_bundle.js`, updates omnibox status, downloads converted buffers, decodes legacy JSON, and surfaces worker errors through existing error dialog logic.
- Risks/study notes: worker lifetime is not explicitly terminated here; status/error handling is message-protocol driven and assumes the worker emits `jobCompleted`.
