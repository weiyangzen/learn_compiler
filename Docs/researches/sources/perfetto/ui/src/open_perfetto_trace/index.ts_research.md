# Research: sources/perfetto/ui/src/open_perfetto_trace/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/open_perfetto_trace/index.ts`
- Purpose: embeddable library for opening a trace in Perfetto UI, either by posting a `Blob` via hidden form or fetching a URL then posting it.
- Key symbols: `OpenTraceOptions`, `openPerfettoTrace()`, `openTraceBlob()`, `fetchAndOpenTrace()`, `updateProgressDiv()`, `PERFETTO_UI_URL`.
- Dependencies/integration: browser `XMLHttpRequest`, `DataTransfer`, hidden multipart form post to `/_open_trace/<timestamp>`, file-size formatting helper.
- Risks/study notes: `OpenTraceOptions.mode` is typed as required but most call sites shown omit it; hidden inputs blindly serialize option values; progress bar DOM is hand-built and minimally typed.
