# Research: sources/perfetto/infra/perfetto.dev/src/gen_ui_reference.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/gen_ui_reference.js`
- Purpose: trivial generator that wraps a TypeScript public UI API file in a fenced code block.
- Important symbols: reads `-i`, writes `-o`, emits ````` + raw file contents + ````` with no parsing.
- Dependencies: `yargs`, Node `fs`; `path` and `PROJECT_ROOT` are present but unused in visible logic.
- Integration role: exposes raw `ui/src/public/index.ts` as reference content instead of generating structured API docs.
- Risks: no semantic extraction, no dead-linking, no syntax highlighting language tag, and unused variables suggest a deliberately minimal or incomplete tool.
- Study notes: this is documentation-by-source-dump.
