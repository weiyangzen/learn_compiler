# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/index.ts`
- Purpose: registers the “Open multiple trace files” command and sidebar entry.
- Important symbols/config: `MULTI_TRACE_COMMAND_ID`; uses a hidden multi-file `<input>` and opens `showMultiTraceModal(files)`.
- Dependencies/integration/risks: DOM file picker plus modal entrypoint; `onTraceLoad()` is intentionally empty. Risk: input element is transient and not appended to DOM, relying on browser support for direct `.click()`.
