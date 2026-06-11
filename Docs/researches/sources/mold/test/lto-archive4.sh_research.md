# Research: sources/mold/test/lto-archive4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-archive4.sh`
Purpose: regression for spurious duplicate-symbol errors when pre-LTO archive extraction becomes unnecessary after LTO codegen emits the symbol itself. Important symbols/config: `asm_sym` defined via inline asm in LTO object, separate archive member also defines it; final link must succeed. Dependencies/integration: symbol claiming/re-resolution around LTO backend. Risks/study notes: comments explain the real ARM/libgcc-style scenario.
