# Research: sources/perfetto/infra/perfetto.dev/src/gen_stats_reference.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/gen_stats_reference.js`
- Purpose: generate Markdown docs for trace-processor stats from C/C++ macro tables in header files.
- Important symbols: `parseTablesInCppFile()` regex-matches `F(...)` macro rows; `trimQuotes()` extracts quoted comment fragments; `tableToMarkdown()` emits an HTML table with stable row ids.
- Dependencies: `yargs`, Node `fs`.
- Integration role: build-time bridge from C++ macro definitions to human-readable docs.
- Risks: parser is brittle to formatting/macros changing shape; malformed quoted strings become `null`; output is HTML-in-Markdown rather than pure markdown tables.
- Study notes: supports multiple `-i` inputs and concatenates all parsed rows.
