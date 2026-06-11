# Research: sources/mold/test/global-offset-table.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/global-offset-table.sh`
Purpose: tests `_GLOBAL_OFFSET_TABLE_` symbol value via `-defsym`. Important symbols/config: executable prints address of `foo` aliased to `_GLOBAL_OFFSET_TABLE_`; section lookup differs on x86 (`.got.plt`) vs others (`.got`). Dependencies/integration: ABI-specific GOT semantics regression. Risks/study notes: script explicitly documents differing architectural meaning of GOT symbol.
