# Research: sources/mold/test/relocatable-merge-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-merge-sections.sh`
Purpose: verifies `--relocatable-merge-sections` merges function sections in relocatable output, while default `-r` preserves them separately. Important symbols/config: object compiled `-ffunction-sections` with `foo` and `bar`; first output keeps `.text.foo/.text.bar`, second omits them. Dependencies/integration: optional section coalescing in relocatable mode. Risks/study notes: affects downstream linker granularity and GC potential.
