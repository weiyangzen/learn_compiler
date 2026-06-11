# Research: sources/llvm-project/llvm/test/MC/ARM/eh-link.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-link.s`
Purpose: checks `.ARM.exidx` sections in COMDAT groups have `Link` fields pointing to the matching grouped `.text` sections. Important symbols are grouped functions `f` and `g`; integration is ELF section metadata correctness for EHABI link-order sections; risk is section-index sensitivity.
