# Research: sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-multiple-sections-dwarf-2.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-multiple-sections-dwarf-2.s`
Purpose: checks DWARF2 behavior when assembly spans multiple executable sections, including the expected warning and duplicated line/aranges coverage without ranges lists. Important symbols are labels `a` and `b`, sections `.text` and `foo`, and relocations into `.debug_info`/`.debug_aranges`; integration is MC debug-info emission constrained by DWARF2 limits; risk is raw-format brittleness.
