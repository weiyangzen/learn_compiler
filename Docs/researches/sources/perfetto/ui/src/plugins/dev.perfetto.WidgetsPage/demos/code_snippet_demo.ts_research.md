# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/code_snippet_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/code_snippet_demo.ts`
- Purpose: demo for `CodeSnippet`, including syntax highlighting, wide content overflow, and optional download filename.
- Important symbols/config: `renderCodeSnippet()`, `language: 'SQL'`, `wide`, `downloadFileName`.
- Dependencies/integration: direct wrapper over `CodeSnippet` plus showcase options.
- Risks/study notes: `downloadFileName` is passed through raw; empty string behavior depends on widget implementation.
