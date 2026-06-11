# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-notype.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-notype.s`
- Purpose: regression for symbolizing common assembly `STT_NOTYPE` symbols, including sized and unsized locals.
- Important symbols/config: global `_start`, global `g_notype` with explicit `.size`, local `l_notype` with `.size`, and `l_notype_nosize` without size; checks both `--inlines` and `--no-inlines`.
- Dependencies/integration: exercises address-range selection in symtab symbolization.
- Risks/study notes: expected output includes one unresolved gap and a TODO for out-of-bounds handling on the last unsized symbol, so the file documents current behavior as much as intended behavior.
