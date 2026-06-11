# Research: sources/perfetto/ui/src/widgets/download_to_file_button.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/download_to_file_button.ts`
- Purpose: button for downloading dynamic/static text content to a file with transient success state.
- Key symbols: `DownloadToFileButtonAttrs`, per-instance `ActionButtonHelper`, `download()` call with optional `filePicker`, and icon swap `Icons.Download`/`Icons.Check`.
- Dependencies/integration: uses `Button`, semantic icons, and `download_utils`.
- Risks/study: same exception-state caveat as `ActionButtonHelper`; content supplier is resolved lazily on click.
