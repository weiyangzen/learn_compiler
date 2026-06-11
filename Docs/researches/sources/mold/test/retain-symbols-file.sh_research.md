# Research: sources/mold/test/retain-symbols-file.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/retain-symbols-file.sh`
Purpose: tests `--retain-symbols-file` filtering of final symbol table. Important symbols/config: file lists `foo` and `baz`, but since `foo` is static and unused, only `baz` remains visible; `bar` and `main` are stripped from symbols. Dependencies/integration: symbol-table retention control. Risks/study notes: applies to output symbol visibility, not section liveness.
