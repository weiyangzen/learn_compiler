# Research: sources/mold/test/relocatable-debug-info.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-debug-info.sh`
Purpose: validates relocatable linking preserves readable DWARF info. Important symbols/config: inputs with `-g`, object dump warnings from Clang cause skip, merged `c.o` must link/run and `objdump --dwarf=info` on it must not warn. Dependencies/integration: debug-info relocation/merge correctness. Risks/study notes: directly inspects consumer-tool complaints.
