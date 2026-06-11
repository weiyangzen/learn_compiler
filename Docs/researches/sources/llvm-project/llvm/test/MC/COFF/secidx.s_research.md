# Research: sources/llvm-project/llvm/test/MC/COFF/secidx.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/secidx.s`
Purpose: verifies `.secidx` emits `IMAGE_REL_I386_SECTION` relocations for symbols in different sections. Important labels are `Lfoo` in `.text` and `Lbar` in `spam`; integration is section-index relocation support, with risk around resolving to section symbols rather than labels.
