# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/instructions_page.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/instructions_page.ts`
- Purpose: global page that converts the current generated trace config to textproto and shows platform-specific command-line instructions.
- Important symbols: `instructionsPage()`, `InstructionsPage`, `traceConfigToTxt()`, per-platform `cmdline`/`docsLink` selection.
- Dependencies/integration: depends on `RecordingManager.genTraceConfig()`, protobuf encoding, `CodeSnippet`, `Anchor`.
- Risks/study notes: generated instructions reflect only current platform assumptions and current config; Chrome/CrOS explicitly notes lack of cmdline support in this UI path.
