# Research: sources/perfetto/ui/src/widgets/code_snippet.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/code_snippet.ts`
- Purpose: read-only code display with copy and optional download actions.
- Key symbols: `CodeSnippetAttrs` (`text`, `language`, `downloadFileName`), `CodeSnippet.view()`, `ButtonBar`, `CopyToClipboardButton`, and `DownloadToFileButton`.
- Dependencies/integration: uses `classNames` and minimal button variants; styling from `code_snippet.scss`.
- Risks/study: code is rendered as plain text inside `<pre><code>` with no highlighting; attr name `class` is normalized into `className`.
