# Research: sources/mold/test/zero-to-bss.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/zero-to-bss.sh`
Purpose: tests `--zero-to-bss` converts zero-initialized custom sections to `NOBITS` while leaving const data as `PROGBITS`. Important symbols/config: `.zero` array and `.const` const array; first build shows both PROGBITS, second converts only `.zero` and still runs. Dependencies/integration: space-saving output transformation. Risks/study notes: skipped on FreeBSD.
