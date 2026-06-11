# Research: sources/perfetto/infra/perfetto.dev/src/gen_sql_tables_reference.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/gen_sql_tables_reference.js`
- Purpose: generate Markdown reference docs and Mermaid relationship graphs from JSON descriptions of trace-processor SQL tables.
- Important symbols: `tableToMarkdown()` emits table inheritance and column docs; `genLink()` anchors by SQL table name; graph generation groups tables by `tablegroup`, adds inheritance edges and join/reference edges.
- Dependencies: `yargs`, Node `fs`; input is pre-generated JSON from C++ tooling outside this subset.
- Integration role: transforms schema-extraction output into docs-site reference content.
- Risks: assumes JSON shape and parent references are valid; markdown escaping is minimal; cyclic parent chains would loop indefinitely.
- Study notes: group ordering is customized so `Tracks`, `Events`, then `Misc` sort first.
