# Research: sources/mold/test/dso-undef.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dso-undef.sh`
Purpose: ensures an executable can satisfy a DSO’s undefined reference using a static archive and export that symbol dynamically. Important symbols/config: `b.so` references `foo`, archive `d.a` defines it, executable references `bar`; final dynsym must contain `foo`. Dependencies/integration: checks resolution path from DSO undef through archive extraction into exe export set. Risks/study notes: subtle area for ELF interposition/import-export logic.
