# Research: sources/mold/test/symtab-section-symbols.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symtab-section-symbols.sh`
Purpose: checks final symbol table includes local section symbols. Important symbols/config: executable from simple `main`; `readelf -s` must show `SECTION LOCAL DEFAULT`. Dependencies/integration: symtab completeness regression. Risks/study notes: section symbols matter to debuggers and post-link tools.
