# Research: sources/perfetto/ui/src/traceconv/index.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/traceconv/index.ts`
- Purpose: Worker entrypoint wrapping the `traceconv` wasm module to convert traces for download, opening in legacy UI, or generating pprof heap dumps.
- Important symbols/config: Message protocol kinds `ConvertTraceAndDownload`, `ConvertTraceAndOpenInLegacy`, `ConvertTraceToPprof`; `runTraceconv`; `downloadFile`, `openTraceInLegacy`, `updateStatus`, `notifyJobCompleted`.
- Dependencies/integration/risk: Uses Emscripten FS/WORKERFS, blob-mounted input `trace.proto`, and worker `postMessage` with transferable buffers. Risks include multiple trace copies, implicit FS layout assumptions under `/tmp/`, and message-kind validation done manually.
